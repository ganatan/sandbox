# 039 — ADR Kafka : démarche de décision fondée sur les contrats et les expérimentations

Statut : proposé, décision finale à prendre après validation.

## 1. Context and Problem Statement

### 1.1. Pourquoi sérialiser ?

Transformer les structures Rust en octets pour les transmettre entre applications. Distinguer le transport (HTTP ou Kafka), le format de sérialisation, le schéma et le contrat complet.

### 1.2. Pourquoi formaliser un contrat ?

Deux applications évoluent indépendamment. Une modification de la structure des données peut rompre leur communication. L'objectif est de détecter les incompatibilités le plus tôt possible.

### 1.3. Démonstration REST : Code First

Deux applications Rust :
- Fournisseur : Axum + Utoipa, génération OpenAPI.
- Consommateur : Progenitor, génération des DTO et du client HTTP.
- Contrat OpenAPI partagé et versionné dans Git.

DTO initial :

```rust
pub struct CountryDto {
    pub id: i32,
    pub name: String,
}
```

Réponse HTTP initiale :

```json
{"id":1,"name":"France"}
```

Le consommateur exploite le champ :

```rust
println!("{}", country.name);
```

Le fournisseur modifie son DTO :

```rust
pub struct CountryDto {
    pub id: i32,
    pub label: String,
}
```

Le fournisseur génère et publie le nouveau contrat OpenAPI. Le consommateur récupère cette version, régénère son client et recompile.

Erreur attendue :

```text
error[E0609]: no field 'name' on type 'CountryDto'
```

La rupture est détectable avant le déploiement. Sans récupération du contrat et recompilation, le consommateur déjà déployé peut rencontrer une erreur de désérialisation à l'exécution. La compilation seule ne garantit pas la compatibilité des versions déployées.

### 1.4. Démonstration Kafka : sans contrat formel partagé

Deux applications Rust utilisent Rdkafka et JSON avec des DTO indépendants.

```text
Producteur Rust -> Kafka (countries) -> Consommateur Rust
```

Reproduire la même modification de name vers label côté producteur, sans modifier le consommateur.

Message initial :

```json
{"id":1,"name":"France"}
```

Nouveau message :

```json
{"id":1,"label":"France"}
```

Les deux applications peuvent compiler indépendamment. Le consommateur qui désérialise vers un DTO exigeant name rencontre une erreur attendue :

```text
missing field `name`
```

Kafka transporte les octets et ne contrôle pas automatiquement le contrat métier.

Question centrale : comment apporter aux communications Kafka un niveau de maîtrise comparable à celui des communications REST ?

La comparaison oppose volontairement une architecture avec contrat partagé à une architecture sans contrat partagé. Elle ne démontre pas une supériorité intrinsèque de REST sur Kafka. Une troisième démonstration Kafka avec JSON Schema et génération de DTO permettra d'isoler l'effet du contrat.

### 1.5. Analyse de l'existant

Identifier les producteurs, consommateurs, topics, formats, DTO, contrats, mécanismes de versionnement, politiques de rétention, déploiements et métriques disponibles dans Prometheus et Grafana.

Vérifier la présence ou l'absence de contrats formels dans l'existant, sans la présupposer. Identifier les contraintes de migration, les volumes et les incidents éventuels de compatibilité.

## 2. Considered Options

### 2.1. Formats de sérialisation

| Format | Schéma | Caractéristique |
|---|---|---|
| JSON | Facultatif | Simplicité, lisibilité |
| Avro | Explicite | Compacité, résolution des schémas |
| Protobuf | Explicite | Encodage binaire, génération de code |
| Thrift | Explicite | Encodage et génération de code |

Le format de sérialisation est indépendant du transport. Comparer les formats avec les mêmes données métier.

### 2.2. Formalisation des contrats

Comparer DTO implicites, schémas explicites et contrats complets AsyncAPI. AsyncAPI décrit les données et les interactions, sans modifier intrinsèquement le fonctionnement de Kafka.

### 2.3. Gestion des contrats

Comparer Git, Confluent Schema Registry et Apicurio Registry.

Git peut suffire avec des contrôles de compatibilité en CI/CD. Un Registry centralise et distribue les schémas et peut contrôler leur compatibilité selon le format et la configuration. Apicurio permet également de stocker OpenAPI et AsyncAPI.

### 2.4. Génération de code

Étudier la génération des DTO et celle de la couche Kafka complète : connexion, publication, consommation et sérialisation. Comparer la maturité des outils Rust et le coût d'un template AsyncAPI personnalisé.

### 2.5. Versionnement

Sans Registry, conserver les schémas nécessaires et identifier le schéma d'écriture par une convention explicite (header Kafka, par exemple).

Avec Registry, utiliser un identifiant de schéma et une bibliothèque cliente compatible pour retrouver le schéma correspondant, avec cache si nécessaire.

Tester la coexistence des versions des applications et la relecture des anciens messages Kafka.

### 2.6. Expérimentations et benchmark

Créer un dépôt technique séparé avec les démonstrations REST et Kafka, les tests de compatibilité et le benchmark Rust + Kafka + Prometheus + Grafana.

Comparer JSON, Avro, Protobuf et Thrift dans des conditions identiques : mêmes données, volumes, ressources, configuration Kafka et conditions de mesure.

Mesurer taille des messages (payload et framing distingués), débit, latence, CPU, mémoire, coûts de sérialisation et désérialisation. Distinguer les mesures locales des mesures de bout en bout. Répéter les essais et documenter les conditions.

Tester également les ruptures de contrat, les évolutions compatibles, les consommateurs déjà déployés et les messages historiques. Comparer le coût opérationnel avec et sans Registry.

## 3. Decision Outcome

Décision en attente des résultats de l'analyse et des expérimentations.

| Question | Choix à justifier |
|---|---|
| Quel format ? | JSON, Avro, Protobuf, Thrift |
| Quel contrat ? | Schéma seul ou AsyncAPI |
| Quelle gestion ? | Git, Registry ou les deux |
| Quelle génération ? | DTO seuls ou couche Kafka complète |
| Quels contrôles ? | Compilation, CI/CD, exécution |

Ne pas imposer une technologie avant d'avoir établi les besoins. Une décision peut retenir JSON avec un schéma explicite si cela répond aux contraintes.

## 4. Pros and Cons

Évaluer chaque option puis la solution retenue : performances, maintenabilité, compatibilité, complexité applicative, infrastructure, maturité Rust, coût de migration et exploitation.

Documenter les compromis, les risques résiduels et les conditions de réévaluation.

## 5. Organisation des livrables

L'ADR conserve le contexte, les options, les résultats essentiels et la décision argumentée. Le dépôt technique séparé contient les exemples complets, les scripts, les tests, les dashboards et les résultats reproductibles.

Ordre de travail :

1. Comprendre la sérialisation.
2. Démontrer le contrôle des contrats REST.
3. Reproduire le problème avec Kafka sans contrat partagé.
4. Analyser l'existant.
5. Étudier les options et reproduire le contrôle avec Kafka.
6. Expérimenter et mesurer.
7. Prendre une décision argumentée.

Les erreurs de compilation et de désérialisation présentées sont des résultats attendus, non des résultats de tests exécutés. Les démonstrations complètes restent à implémenter et à valider.

**Un ADR ne doit pas justifier une décision prise à l'avance. Il doit expliquer pourquoi une décision a été prise plutôt qu'une autre.**

## Documents complémentaires

- [035 — Contrats de communication REST et Kafka](035-contrats-communication-rest-kafka-rust.md)
- [036 — Contrats, schémas et sérialisation](036-contrats-schemas-serialisation-openapi-asyncapi.md)
- [037 — Versionnement et Schema Registry](037-rest-kafka-contrats-versionnement-schema-registry.md)
- [038 — Génération de code Rust Kafka avec AsyncAPI](038-asyncapi-generation-code-rust-kafka.md)
