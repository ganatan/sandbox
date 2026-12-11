# 041 — Gouvernance des contrats : pratiques industrielles et registres

## 1. Objectif

Comparer les pratiques industrielles de gestion des contrats de communication et les solutions disponibles afin d'alimenter l'ADR Kafka. Les exemples ci-dessous représentent des usages documentés, pas des inventaires exhaustifs des architectures internes.

## 2. Pratiques industrielles

| Entreprise | Technologies ou pratiques | Gestion des contrats |
|---|---|---|
| Netflix | Protobuf, gRPC, Avro, Kafka, GraphQL | Registres internes spécialisés ; Confluent documenté dans certains usages |
| Amazon AWS | Smithy, génération de SDK | Modèles d'interfaces et outils de génération |
| Google | Protobuf, gRPC | Conception des interfaces et génération de code |
| LinkedIn | Kafka, schémas de messages | Registry interne documenté |
| Mercedes-Benz | OpenAPI, AsyncAPI, Kafka | Description unifiée des communications |
| LEGO | AsyncAPI | Plateforme interne et provisionnement des ressources |
| ADEO | AsyncAPI | Git et CI/CD, génération documentaire |
| Raiffeisen Bank | AsyncAPI | GitOps et Kubernetes |

Ces exemples ne démontrent pas que ces entreprises utilisent Apicurio. Les usages précis et leur actualité doivent être vérifiés avant citation dans l'ADR final.

## 3. Solutions disponibles

| Solution | Responsabilité |
|---|---|
| Git | Stockage et versionnement des contrats |
| Swagger Editor | Conception OpenAPI |
| AsyncAPI Studio | Conception AsyncAPI |
| Confluent Schema Registry | Gestion des schémas de sérialisation |
| Karapace | Alternative compatible avec l'API Confluent |
| Redpanda Schema Registry | Gestion des schémas de sérialisation |
| AWS Glue Schema Registry | Gestion des schémas dans AWS |
| Apicurio Designer | Conception des contrats |
| Apicurio Registry | Centralisation des contrats et schémas |
| Registry propriétaire | Solution développée et maintenue en interne |

GraphQL n'est pas un concurrent d'Apicurio : il définit un langage de requête et un système de types. Un registre de schémas GraphQL, comme celui documenté par Netflix, remplit en revanche une partie des responsabilités d'Apicurio.

## 4. Couverture des registres

| Solution | JSON Schema | Avro | Protobuf | OpenAPI | AsyncAPI |
|---|---|---|---|---|---|
| Confluent | Oui | Oui | Oui | Non natif | Non natif |
| Karapace | Oui | Oui | Oui | Non natif | Non natif |
| Redpanda | Oui | Oui | Oui | Non natif | Non natif |
| AWS Glue | Oui | Oui | Oui | Non natif | Non natif |
| Apicurio | Oui | Oui | Oui | Oui | Oui |

Cette matrice concerne les formats pris en charge nativement dans les solutions comparées. Elle ne constitue pas un inventaire exhaustif du marché. Les versions, extensions, licences et règles de compatibilité doivent être qualifiées. Stocker un format ne signifie pas nécessairement pouvoir vérifier toutes ses évolutions incompatibles.

## 5. Quatre usages des contrats

| Usage | Objectif | Exemple industriel |
|---|---|---|
| Documentation | Décrire les communications | Mercedes-Benz, ADEO |
| Génération de code | Générer les interfaces et clients | AWS, Google |
| Gestion des schémas | Centraliser et versionner les données | Netflix, LinkedIn |
| Provisionnement | Automatiser les ressources de messagerie | LEGO |

Ces usages sont complémentaires. La génération de code et le provisionnement nécessitent des outils adaptés ; ils ne sont pas automatiquement fournis par un registre.

## 6. Architecture candidate

```text
Apicurio Designer
        |
Apicurio Registry
        |-- OpenAPI
        |-- AsyncAPI
        |-- JSON Schema
        |-- Avro
        |-- Protobuf
        |-- GraphQL
        |
CI/CD : validation, génération, compilation, tests
        |
        +-- Applications Rust REST / HTTP
        +-- Applications Rust Kafka
```

Git conserve le code applicatif et peut également conserver les sources des contrats. Apicurio peut constituer la référence des versions approuvées et publiées. Les pipelines récupèrent des versions précises pour assurer la reproductibilité.

## 7. Conclusion pour l'ADR

Les grandes entreprises peuvent combiner des outils spécialisés ou développer leurs propres plateformes. Apicurio est un candidat intéressant parmi les registres comparés pour un besoin commun REST et Kafka, car il couvre à la fois les schémas de sérialisation et les descriptions d'interfaces.

Il faut comparer cette solution à une architecture plus simple reposant sur Git et des contrôles CI/CD, ainsi qu'à un registre spécialisé Kafka.

La décision dépendra de l'analyse de l'existant, de la maturité des outils Rust, des capacités réelles du Designer, des tests de compatibilité, du coût opérationnel et du benchmark.

Aucune adoption définitive n'est décidée à ce stade.

## 8. Références de départ

- Netflix TechBlog : https://netflixtechblog.com/
- AWS Smithy : https://smithy.io/
- AWS Well-Architected, REL03-BP03 : https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_service_architecture_api_contracts.html
- Google API Design Guide : https://cloud.google.com/apis/design
- Mercedes-Benz, Kafka Summit London 2023 : https://www.confluent.io/events/kafka-summit-london-2023/building-real-time-push-apis-using-kafka-as-the-customer-facing-interface/
- AsyncAPI : https://www.asyncapi.com/
- Apicurio Registry : https://www.apicur.io/registry/

Ces liens sont des points de départ pour la qualification documentaire. Les articles précis relatifs aux autres retours industriels et les versions des produits n'ont pas été revérifiés lors de la rédaction de cette synthèse.

## Documents complémentaires

- [037 — Versionnement et Schema Registry](037-rest-kafka-contrats-versionnement-schema-registry.md)
- [039 — Démarche ADR Kafka](039-adr-kafka-serialization-demonstration-rest-contrats.md)
- [040 — Contract First avec Apicurio](040-contract-first-apicurio-openapi-asyncapi.md)
