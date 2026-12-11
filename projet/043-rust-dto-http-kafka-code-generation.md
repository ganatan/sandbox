# 043 - Rust : génération des DTO et des mécanismes HTTP et Kafka

Date : 2026-12-11

## 1. Objectif

Quatre services Rust indépendants peuvent partager des schémas versionnés, générer leurs modèles IN/OUT et compiler leur code métier sans maintenir manuellement des copies indépendantes. La génération des mécanismes de communication est un objectif supplémentaire, distinct du choix de sérialisation.

## 2. Bibliothèques de sérialisation

| Responsabilité | JSON | Avro | Protobuf | Thrift |
|---|---|---|---|---|
| Schéma | .schema.json | .avsc | .proto | .thrift |
| Génération DTO IN | typify | rsgen-avro | prost-build | thrift compiler |
| Génération DTO OUT | typify | rsgen-avro | prost-build | thrift compiler |
| Désérialisation IN | serde_json | apache-avro | prost | thrift |
| Sérialisation OUT | serde_json | apache-avro | prost | thrift |
| Outil externe | Aucun | Aucun | protoc | thrift --gen rs |
| Transport Kafka | rdkafka | rdkafka | rdkafka | rdkafka |

Les DTO IN et OUT doivent être définis séparément dans les schémas lorsqu'ils représentent des données différentes. La direction IN/OUT est relative au service.

| Format | IN | OUT |
|---|---|---|
| JSON | serde_json::from_slice | serde_json::to_vec |
| Avro | from_avro_datum | to_avro_datum |
| Protobuf | Message::decode | Message::encode_to_vec |
| Thrift | read_from_in_protocol | write_to_out_protocol |

Avro nécessite de connaître le schéma d'écriture pour décoder correctement les données ; Thrift nécessite un protocole identique entre producteurs et consommateurs (par exemple Compact). Les opérations Avro peuvent nécessiter une conversion entre Value et le modèle Rust.

## 3. Mécanismes HTTP et Kafka

| Responsabilité | HTTP | Kafka |
|---|---|---|
| Contrat | OpenAPI | AsyncAPI |
| Générateur | OpenAPI Generator (rust, rust-server, rust-axum) | AsyncAPI Generator + templates Rust adaptés |
| Réception IN | axum (serveur) | rdkafka Consumer |
| Émission OUT | axum (réponse) ou reqwest (client) | rdkafka Producer |
| Destination | route HTTP | topic Kafka |
| Runtime | tokio | tokio |
| Documentation Code First | utoipa | documentation des messages et topics |
| Automatisation | Cargo / CI/CD | Cargo / CI/CD |

Le générateur OpenAPI rust est destiné aux clients, rust-server aux serveurs Hyper/Tower et rust-axum aux serveurs Axum (bêta). La génération complète des wrappers Kafka en Rust nécessite de choisir ou de développer des templates adaptés ; AsyncAPI seul ne fournit pas cette mécanique.

## 4. Code généré et code métier

| Composant | Schémas seuls | Contrats OpenAPI / AsyncAPI |
|---|---|---|
| DTO IN / OUT | Générables | Générables |
| Router HTTP | Manuel | Générable |
| Interface Controller et adaptateur HTTP | Manuel | Générable en partie ou totalement selon le générateur |
| Client HTTP | Manuel | Générable |
| Constantes de topics | Manuel | Générables via templates |
| Interfaces et wrappers Kafka Producer / Consumer | Manuel | Générables via templates |
| Service métier | Manuel | Manuel |
| Repository | Manuel | Manuel |

Le développeur maintient les contrats, les adaptateurs nécessaires, les règles métier et la persistance. Il reste responsable de la sécurité, des erreurs, de la résilience, des offsets Kafka, de l'idempotence et des tests. Le code généré ne doit pas être modifié à la main.

## 5. Deux niveaux de solution

### Niveau 1 : schémas partagés

Git ou Registry -> schémas versionnés -> génération Rust -> cargo build.

Cette solution suffit si le besoin concerne les données et le typage. JSON Schema + typify est une option simple pour REST ; utoipa peut documenter l'interface HTTP à partir du code. Pour Kafka, choisir JSON, Avro, Protobuf ou Thrift selon les résultats des tests et du benchmark.

### Niveau 2 : contrats de communication

OpenAPI / AsyncAPI -> génération DTO et adaptateurs de communication -> cargo build.

Cette solution se justifie si le besoin inclut la standardisation des routes, opérations, réponses, topics et mécanismes de communication. Les contrats peuvent être stockés dans Git ou Apicurio selon les types d'artefacts pris en charge. La présence d'un Registry n'est pas obligatoire pour la génération.

## 6. Pipeline recommandée

1. Récupérer une version immuable des schémas et contrats.
2. Valider leur syntaxe et contrôler la compatibilité avec les versions déployées.
3. Générer les DTO et adaptateurs avant compilation (build.rs lorsque compatible, ou étape CI dédiée).
4. Compiler les quatre services.
5. Exécuter les tests unitaires, contractuels et d'intégration HTTP/Kafka.
6. Déployer progressivement en respectant les versions compatibles.

La compilation détecte les incompatibilités de types dans chaque application, mais ne garantit ni la compatibilité des versions déployées indépendamment ni la conformité métier. Les connexions HTTP et Kafka sont établies à l'exécution.

## 7. Conclusion

Les quatre formats permettent la génération automatique des modèles. Les contrats OpenAPI et AsyncAPI ajoutent la possibilité de générer les mécanismes de communication et de concentrer le développement sur le métier. Choisir le niveau d'automatisation proportionné au besoin ; ne pas imposer une infrastructure ou un générateur sans démonstration de sa valeur.

## 8. Références

- https://docs.rs/typify/
- https://docs.rs/rsgen-avro/
- https://docs.rs/apache-avro/
- https://docs.rs/prost-build/
- https://docs.rs/prost/
- https://docs.rs/thrift/
- https://github.com/apache/thrift/blob/master/tutorial/rs/README.md
- https://docs.rs/rdkafka/
- https://openapi-generator.tech/docs/generators/rust/
- https://openapi-generator.tech/docs/generators/rust-axum/
- https://openapi-generator.tech/docs/generators/rust-server/
- https://www.asyncapi.com/
- https://doc.rust-lang.org/cargo/reference/build-scripts.html
