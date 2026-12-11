# 035 — Contrats de communication REST et Kafka en Rust

## 1. Principe fondamental

Deux applications communiquent en respectant un contrat commun, centralisé et versionné (Single Source of Truth). L'objectif est de prévenir les incompatibilités entre producteurs et consommateurs.

## 2. Les contrats

| Technologie | Responsabilité |
|---|---|
| JSON Schema | Décrire la structure des données JSON |
| OpenAPI | Décrire les interactions HTTP et les données |
| AsyncAPI | Décrire les canaux, opérations et messages événementiels |
| Avro, Protobuf, Thrift | Définir les données et leur encodage |

OpenAPI 3.1 utilise JSON Schema pour décrire les données. AsyncAPI peut également décrire les schémas des messages. JSON Schema seul suffit pour formaliser la structure des données, indépendamment du transport.

## 3. Outils Rust

| Outil | Responsabilité |
|---|---|
| Utoipa | Générer OpenAPI |
| Schemars | Générer JSON Schema |
| Typify | Générer les DTO Rust depuis JSON Schema |
| Progenitor | Générer les DTO et le client HTTP depuis OpenAPI |
| Serde | Sérialiser et désérialiser |
| Pact | Tester les interactions contractuelles |

## 4. Centralisation

- Git : stockage et versionnement des fichiers de contrat.
- Schema Registry : service spécialisé de stockage, distribution et versionnement, avec contrôle de compatibilité selon le format et la configuration.

Un registre n'est pas obligatoire. Certains registres, comme Apicurio, prennent aussi en charge OpenAPI et AsyncAPI.

## 5. Deux catégories d'erreurs

| Erreur | Exemple |
|---|---|
| Erreur de contrat | Le producteur envoie `label`, le consommateur attend `name`. |
| Erreur opérationnelle | Le contrat est respecté, mais le serveur est indisponible ou la ressource inexistante. |

La génération des DTO et la compilation permettent de détecter certaines incompatibilités si le consommateur récupère le nouveau contrat. Sans recompilation, son exécutable conserve les anciens types. Pact permet de vérifier les attentes enregistrées du consommateur sans le recompiler, dans la limite des interactions testées.

## 6. Architecture REST

```text
API 1 (Utoipa)
    ↓
OpenAPI (Git)
    ↓
API 2 (Progenitor)
    ↓
Compilation Cargo
```

À l'exécution, les deux API communiquent directement en HTTP. Git n'intervient pas.

## 7. Architecture Kafka avec JSON

```text
Producer (Schemars)
    ↓
JSON Schema (Git)
    ↓
Consumer (Typify)
    ↓
Compilation Cargo
```

À l'exécution, le producteur sérialise les données avec Serde, Kafka transporte les messages et le consommateur les désérialise. Rdkafka assure les échanges avec Kafka. AsyncAPI peut compléter le schéma pour formaliser les topics et les opérations.

## 8. Compatibilité et déploiement

La CI/CD doit vérifier la compatibilité des contrats et des versions déjà déployées. Avec Kafka, elle doit également tenir compte des anciens messages conservés dans les topics. La compilation seule ne garantit ni la compatibilité des exécutables existants ni la conformité de toutes les données à l'exécution.

Les architectures proposées privilégient Git et la simplicité, sans serveur supplémentaire. Le choix des versions des bibliothèques et leur compatibilité effective restent à valider dans un prototype.

**Centraliser le contrat, le versionner, générer le code et vérifier la compatibilité.**
