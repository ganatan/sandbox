# 044 — ADR — Kafka Message Serialization and Contract Management

**Statut :** Proposed  
**Périmètre :** Communications interservices Rust et Kafka  
**Objectif :** Fiabiliser les échanges de données et maîtriser l'évolution des contrats.

## 1. Context and Problem Statement

### 1.1. Définitions

| Terme | Définition |
|---|---|
| Schéma | Description formelle de la structure et des types des données échangées. |
| Contrat | Accord entre applications définissant les données échangées et les modalités de communication. |
| Registry | Service centralisé permettant de stocker, versionner et contrôler la compatibilité des schémas ou contrats. |

### 1.2. Pourquoi sérialiser ?

Les applications manipulent des structures de données en mémoire. Pour communiquer, elles doivent transformer ces structures en octets, puis reconstruire les données côté consommateur.

**DTO → Sérialisation → Transport → Désérialisation → DTO**

Kafka transporte les octets indépendamment du format utilisé : JSON, Avro, Protobuf ou Thrift.

La sérialisation répond au besoin de transmission. Le contrat répond au besoin de compréhension commune des données.

### 1.3. Exemple REST avec OpenAPI

Considérons deux applications Rust communiquant via HTTP :

- Application A : fournisseur, utilisant Axum et Utoipa.
- Application B : consommateur, utilisant Progenitor.
- OpenAPI : contrat généré depuis le fournisseur selon une approche Code First.

Le fournisseur expose initialement le DTO suivant :

```rust
pub struct CountryDto {
    pub id: i32,
    pub name: String,
}
```

Le consommateur utilise le client généré depuis OpenAPI :

```rust
let country = client.get_country(1).await?;
println!("{}", country.name);
```

Le fournisseur remplace ensuite le champ `name` par `label`.

Après publication du nouveau contrat OpenAPI, régénération du client et recompilation du consommateur, l'erreur attendue est :

```text
error[E0609]: no field 'name' on type 'CountryDto'
```

Le contrat permet ainsi de détecter certaines incompatibilités avant le déploiement.

Cette protection nécessite cependant une récupération effective du contrat et une recompilation. La compatibilité des applications déjà déployées doit également être contrôlée.

### 1.4. Exemple Kafka sans contrat partagé

Considérons deux applications Rust utilisant Rdkafka et JSON, avec des DTO définis indépendamment.

Le producteur publie initialement :

```json
{"id":1,"name":"France"}
```

Après modification du DTO, il publie :

```json
{"id":1,"label":"France"}
```

Les deux applications peuvent compiler indépendamment. Cependant, le consommateur qui attend toujours le champ `name` rencontre une erreur de désérialisation :

```text
missing field `name`
```

L'incompatibilité est découverte à l'exécution.

Le problème ne provient pas de Kafka ou de JSON, mais de l'absence de contrat partagé et de contrôle de compatibilité.

### 1.5. Analyse de l'existant

Avant toute décision, identifier :

- Les producteurs, consommateurs et topics Kafka.
- Les formats de sérialisation et DTO existants.
- Les contrats et mécanismes de versionnement disponibles.
- Les volumes, performances et contraintes de rétention.
- Les métriques disponibles dans Prometheus et Grafana.

**Problématique : comment garantir la fiabilité des communications Kafka, maîtriser l'évolution des données et optimiser les performances sans introduire une complexité excessive ?**

## 2. Considered Options

### 2.1. Formats de sérialisation

| Format | Schéma | Bibliothèque Rust | Caractéristique |
|---|---|---|---|
| JSON | Facultatif | serde_json | Simplicité et lisibilité |
| Avro | Explicite | apache-avro | Compacité et évolution des schémas |
| Protobuf | Explicite | prost | Encodage binaire, génération de code et identification numérique des champs |
| Thrift | Explicite | thrift | Encodage et génération de code |

Pour les mêmes données :

```json
{"id":1,"name":"France"}
```

JSON représente 24 octets, contre 8 octets pour l'encodage Avro binaire brut de cet exemple.

JSON transporte les noms des propriétés. Avro nécessite de connaître le schéma d'écriture pour interpréter les données.

Cette différence de taille, hors métadonnées et framing, ne suffit pas à justifier un changement de format.

### 2.2. Formalisation des contrats

Trois niveaux sont envisageables :

| Niveau | REST | Kafka |
|---|---|---|
| Contrat implicite | DTO | DTO |
| Contrat des données | JSON Schema | JSON Schema, Avro, Protobuf, Thrift |
| Contrat complet | OpenAPI | AsyncAPI |

OpenAPI et AsyncAPI permettent de décrire les données et les interactions.

**Contrat complet = schémas des données + mécanismes de communication.**

Un contrat explicite permet également de générer les DTO et, selon les outils disponibles, les clients HTTP, les producteurs et les consommateurs Kafka.

Deux approches sont possibles :

- **Code First :** générer le contrat depuis le code.
- **Contract First :** définir le contrat avant de générer le code.

### 2.3. Gestion et versionnement des contrats

**Option A — Git et CI/CD**

Les contrats sont stockés et versionnés dans Git. Les applications récupèrent les versions nécessaires avant leur compilation.

Les contrôles de compatibilité et la distribution des schémas sont intégrés aux pipelines. Buf constitue un exemple d'outillage de contrôle des évolutions Protobuf.

**Option B — Schema Registry spécialisé**

Confluent, Karapace ou Redpanda permettent de centraliser les schémas JSON Schema, Avro et Protobuf.

Avec Avro ou Protobuf, un identifiant de schéma peut accompagner le message Kafka. Le consommateur récupère le schéma d'écriture correspondant auprès du registre si nécessaire.

Cette approche facilite notamment la lecture des messages historiques.

**Option C — Registre centralisé des contrats**

Apicurio Registry permet de centraliser les schémas de sérialisation ainsi que les contrats OpenAPI et AsyncAPI.

Apicurio Designer permet d'envisager leur conception avant le développement des applications, sous réserve de validation des fonctionnalités de la version retenue.

Cette approche étend la gouvernance des contrats aux communications HTTP et Kafka.

### 2.4. Retours industriels

| Entreprise | Pratique documentée |
|---|---|
| Netflix | Kafka, Avro et registres de schémas |
| Amazon AWS | Smithy et génération de code |
| Google | Protobuf et gRPC |
| LinkedIn | Kafka et Schema Registry |
| Mercedes-Benz | OpenAPI, AsyncAPI et Kafka |
| LEGO | AsyncAPI et automatisation de l'infrastructure |

Ces pratiques illustrent l'intérêt des contrats explicites, du versionnement et de l'automatisation. Elles ne justifient pas à elles seules le choix d'une technologie particulière.

### 2.5. Benchmark expérimental

#### 2.5.1. Architecture

Quatre applications Rust ont été développées pour comparer JSON, Avro, Protobuf et Thrift avec Kafka, Prometheus et Grafana.

```mermaid
flowchart TD
    A[Données de référence] --> B[Rust JSON]
    A --> C[Rust Avro]
    A --> D[Rust Protobuf]
    A --> E[Rust Thrift]
    B --> F[Kafka]
    C --> F
    D --> F
    E --> F
    F --> G[Consommateurs]
    B --> H[Prometheus]
    C --> H
    D --> H
    E --> H
    G --> H
    H --> I[Grafana]
```

#### 2.5.2. Conditions expérimentales illustratives

| Paramètre | Configuration simulée |
|---|---|
| Messages par format | 1 000 |
| Données métier | Identiques |
| Compression Kafka | Désactivée |
| Infrastructure | Identique |
| Collecte | Prometheus |
| Visualisation | Grafana |

#### 2.5.3. Résultats — Dashboard Grafana

![Dashboard Grafana simulé — 1 000 messages par format, CPU, volumétrie et rapidité](044-kafka-benchmark-gauges.svg)

> Valeurs fictives à remplacer par les mesures réelles. CPU à charge identique, volumétrie utile (Ko décimaux), débit de traitement (milliers de messages/s).

#### 2.5.4. Analyse

Dans cette simulation, Avro présente la meilleure compacité, tandis que Protobuf offre le meilleur compromis entre rapidité, volumétrie et consommation des ressources.

Au-delà des performances, la génération automatique des DTO, l'identification numérique des champs et l'outillage de contrôle de compatibilité constituent des critères complémentaires favorables à Protobuf.

## 3. Decision Outcome

### 3.1. Orientation proposée

Adopter progressivement des contrats explicites pour les communications Kafka et intégrer les contrôles de compatibilité dans la CI/CD.

**Protobuf est retenu comme format de sérialisation de référence pour les nouveaux échanges Kafka**, sous réserve de confirmation des résultats expérimentaux et des contraintes opérationnelles.

Ce choix repose sur :

- La formalisation des schémas.
- La génération automatique des DTO.
- La maîtrise de l'évolution des contrats.
- L'équilibre entre performances et consommation des ressources.
- L'intégration des contrôles de compatibilité dans la CI/CD.

Évaluer Apicurio comme candidat à une gouvernance commune des contrats REST et Kafka.

Architecture candidate :

```text
Conception des contrats
          |
Apicurio Designer
          |
Apicurio Registry
          |
OpenAPI / AsyncAPI / Schemas
          |
CI/CD
          |
Generation du code
          |
Applications Rust
```

### 3.2. Décisions

| Responsabilité | Décision proposée |
|---|---|
| Sérialisation Kafka | **Protobuf** |
| Schémas | Définitions `.proto` partagées |
| Contrats REST | OpenAPI |
| Contrats Kafka | AsyncAPI à évaluer |
| Gouvernance | Git et/ou Registry |
| Registre centralisé | Apicurio à évaluer |
| Génération | DTO et couche de communication selon la maturité des outils |
| Compatibilité | Compilation, CI/CD et exécution |

Ne pas remplacer systématiquement JSON dans les applications existantes si ses performances répondent aux besoins.

Ne pas introduire un Schema Registry si Git et la CI/CD apportent un niveau de maîtrise suffisant.

Privilégier une adoption progressive, en fonction des besoins et des opportunités d'évolution des applications.

## 4. Pros and Cons

| Solution | Avantages | Inconvénients |
|---|---|---|
| JSON sans schéma formel | Simplicité, lisibilité | Incompatibilités potentiellement découvertes tardivement |
| JSON avec schéma | Contrat explicite, migration limitée | Validation et génération à intégrer |
| Avro | Compacité, résolution des schémas | Gestion des schémas d'écriture |
| **Protobuf** | Compacité, génération de code, évolution binaire et outillage de compatibilité | Gestion des définitions et des numéros de champs |
| Thrift | Contrats typés, génération de code | Intégration Rust à qualifier |
| Git | Simplicité, traçabilité | Distribution et contrôles à automatiser |
| Registry spécialisé | Gestion dynamique des schémas | Infrastructure supplémentaire |
| Apicurio | Gouvernance commune REST et Kafka | Infrastructure et intégrations à qualifier |
| AsyncAPI | Formalisation des interactions | Génération Rust à évaluer |

### Conclusion

L'objectif n'est pas uniquement de sélectionner un format de sérialisation, mais de garantir la fiabilité des communications entre applications évoluant indépendamment.

L'utilisation de schémas explicites, de contrats partagés et de mécanismes de contrôle de compatibilité constitue le socle de cette démarche.

**Protobuf est privilégié pour son équilibre entre performances, maintenabilité et maîtrise de l'évolution des contrats.**

La centralisation des contrats et l'intégration des contrôles dans la CI/CD complètent cette orientation.

**Maximum de fiabilité, minimum de complexité.**

---

Les exemples et erreurs sont illustratifs, non issus de tests exécutés. Les quatre applications de benchmark sont déclarées réalisées ; les mesures réelles et le protocole restent à intégrer. Le dashboard de ce document est une simulation. L'analyse de l'existant reste à compléter. Les références industrielles et capacités des outils doivent être qualifiées avant la décision définitive.

Documents complémentaires : [039 — Démarche ADR](039-adr-kafka-serialization-demonstration-rest-contrats.md), [040 — Contract First](040-contract-first-apicurio-openapi-asyncapi.md), [041 — Pratiques industrielles](041-gouvernance-contrats-pratiques-industrielles-registres.md).
