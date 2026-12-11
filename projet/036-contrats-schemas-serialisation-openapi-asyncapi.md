# 036 — Contrats, schémas et sérialisation : REST et Kafka

## 1. Les quatre couches fondamentales

| Couche | Responsabilité | Technologies |
|---|---|---|
| Communication | Transporter les données | HTTP, Kafka |
| Sérialisation | Encoder et décoder | JSON, Avro, Protobuf, Thrift |
| Schéma | Définir la structure des données | JSON Schema, Avro Schema, Protobuf, Thrift IDL |
| Contrat complet | Décrire les données et les interactions | OpenAPI, AsyncAPI |

Le mécanisme de communication est indépendant du format de sérialisation. REST est un style architectural, HTTP un protocole et Kafka une plateforme de messagerie événementielle.

## 2. Les schémas

| Caractéristique | JSON | Avro | Protobuf | Thrift |
|---|---|---|---|---|
| Fichier conventionnel | .json | .avsc | .proto | .thrift |
| Schéma formel nécessaire au fonctionnement standard typé | Non | Oui | Oui | Oui |
| Encodage binaire | Non | Oui | Oui | Possible |
| Génération de DTO | Possible | Possible | Possible | Possible |

JSON Schema décrit et valide les données indépendamment de leur sérialisation. Avro, Protobuf et Thrift définissent également les informations utilisées pour leur encodage. Le schéma ne contient pas l'algorithme de sérialisation : la bibliothèque l'implémente.

Avec JSON, un contrat peut rester implicite dans les structures Rust. Avec Avro, le producteur utilise un schéma d'écriture et le consommateur doit connaître celui-ci pour décoder les données. Un schéma de lecture compatible peut permettre une évolution des structures.

JSON privilégie la simplicité et la liberté. Les autres formats imposent davantage de contraintes structurelles. Cela ne garantit pas automatiquement la compatibilité ni la validité fonctionnelle.

## 3. OpenAPI et AsyncAPI

| | OpenAPI | AsyncAPI |
|---|---|---|
| Origine | Swagger, 2010 | Fran Méndez, 2016 |
| Données | JSON Schema (OpenAPI 3.1) | JSON Schema, Avro, Protobuf, etc. |
| Interactions | Endpoints, méthodes HTTP, paramètres, réponses, sécurité | Canaux, topics, publication, consommation, protocoles, sécurité |

**Contrat complet = contrat des données + contrat des interactions.**

OpenAPI et AsyncAPI sont facultatifs. Les schémas seuls peuvent suffire si l'objectif est uniquement de contrôler les données.

OpenAPI peut documenter une réponse HTTP binaire Avro, mais ne prend pas nativement en charge le langage de schéma Avro. Celui-ci doit être documenté séparément ou via une extension. AsyncAPI permet de déclarer plusieurs formats de schémas, selon la version et les outils utilisés.

## 4. Outils Rust

| Outil | Responsabilité |
|---|---|
| Schemars | Générer JSON Schema |
| Utoipa | Générer OpenAPI |
| Typify | Générer les DTO depuis JSON Schema |
| Progenitor | Générer les DTO et le client HTTP depuis OpenAPI |
| OpenAPI Generator | Générer du code depuis OpenAPI |
| Serde / serde_json | Sérialiser et désérialiser en JSON |
| apache-avro | Exploiter les schémas et sérialiser en Avro |
| Prost | Générer les types et sérialiser en Protobuf |
| Pact | Tester les contrats d'interaction |
| Reqwest | Communiquer en HTTP |
| Rdkafka | Communiquer avec Kafka |

## 5. Architectures possibles

| Architecture | Chaîne technique |
|---|---|
| REST, données uniquement | Schemars → JSON Schema (Git) → Typify + Reqwest |
| REST, contrat complet | Utoipa → OpenAPI (Git) → Progenitor |
| Kafka, JSON | Schemars → JSON Schema (Git) → Typify + Rdkafka |
| Kafka, Avro | apache-avro ↔ Avro Schema (Git ou Registry) ↔ apache-avro |

AsyncAPI peut compléter les architectures Kafka pour formaliser les interactions.

Utoipa + Typify constitue une approche hybride : extraction des schémas depuis OpenAPI, génération des DTO et écriture manuelle du client HTTP. Elle est pertinente si OpenAPI sert aussi à la documentation ou à d'autres consommateurs.

## 6. Centralisation des contrats

| Solution | Responsabilité |
|---|---|
| Git | Stocker, partager et versionner |
| Schema Registry | Stocker, distribuer, versionner et éventuellement contrôler la compatibilité |

Un Schema Registry n'est obligatoire ni pour Kafka ni pour Avro. Le consommateur Avro doit toutefois disposer du schéma d'écriture correspondant au message.

## 7. Sécurisation des communications

| Étape | Objectif |
|---|---|
| Conception | Définir un contrat commun |
| Compilation | Détecter certaines incompatibilités grâce aux types générés |
| CI/CD | Vérifier les versions et les interactions, éventuellement avec Pact |
| Exécution | Gérer les erreurs de désérialisation et les erreurs opérationnelles |

Une erreur de contrat peut survenir lorsque le producteur remplace name par label alors que le consommateur attend name. Une erreur opérationnelle peut survenir malgré un contrat respecté : indisponibilité, timeout ou ressource inexistante.

La compilation ne garantit pas la compatibilité des applications déjà déployées. Kafka introduit également la problématique des anciens messages conservés dans les topics.

## 8. Bonnes pratiques

| Architecture | Approche privilégiée |
|---|---|
| REST classique | JSON + OpenAPI |
| REST avec contrôle des données uniquement | JSON + JSON Schema |
| Kafka simple | JSON + JSON Schema |
| Kafka avec contraintes binaires | Avro ou Protobuf |
| Kafka avec contrat complet | AsyncAPI + schéma adapté |

Ces choix sont des points de départ, pas des règles absolues. La compatibilité des outils et les performances doivent être validées par un prototype et, si nécessaire, un benchmark.

## Conclusion

**Centraliser le contrat, le versionner, générer le code, contrôler la compatibilité et privilégier la simplicité.**

Ne jamais introduire une complexité technique sans besoin identifié.
