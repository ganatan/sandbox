# 032 — Kafka : ADR et repository de benchmark

## 1. Objectif

Produire deux livrables distincts : un ADR qui justifie la décision architecturale et un repository de benchmark qui fournit les preuves expérimentales reproductibles.

## 2. Livrable 1 : ADR

L'ADR doit rester court et compréhensible. Il ne contient pas un tutoriel Rust ni les configurations complètes de Kafka ou Grafana.

| Section | Question |
|---|---|
| Contexte | Pourquoi Kafka dans cette architecture ? |
| Problématique | Pourquoi sérialiser les messages ? |
| Alternatives | Pourquoi comparer Raw Bytes, JSON, Avro, Protobuf et Thrift ? |
| Méthodologie | Pourquoi un benchmark et comment garantir sa pertinence ? |
| Résultats | Qu'avons-nous réellement mesuré ? |
| Décision | Quelle solution retenir et pourquoi ? |
| Conséquences | Quels bénéfices, risques et contraintes ? |

Kafka est ici une hypothèse du contexte existant, non une nouvelle décision de transport. L'ADR reste Proposed jusqu'à validation de la décision. Il référence le commit ou tag du benchmark, les scénarios exécutés et les résultats associés. Une décision peut aussi être de conserver la solution existante si les gains ne justifient pas une migration.

## 3. Livrable 2 : repository de benchmark

Nom proposé : `kafka-serialization-benchmark`.

```text
kafka-serialization-benchmark/
├── src/
│   ├── main.rs
│   ├── model.rs
│   ├── config.rs
│   ├── codecs/
│   │   ├── mod.rs
│   │   ├── raw.rs
│   │   ├── json.rs
│   │   ├── avro.rs
│   │   ├── protobuf.rs
│   │   └── thrift.rs
│   ├── kafka/
│   │   ├── mod.rs
│   │   ├── producer.rs
│   │   └── consumer.rs
│   └── metrics.rs
├── schemas/
├── tests/
├── benches/
├── prometheus/
├── grafana/
├── scripts/
├── results/
├── Cargo.toml
├── Cargo.lock
├── compose.yaml
└── README.md
```

Cette arborescence est une proposition, pas un repository déjà implémenté. Le prototype repose sur une seule base de code Rust, avec un format sélectionnable et des processus producer/consumer pouvant être exécutés indépendamment. Les codecs partagent le même modèle métier.

## 4. Les cinq pistes

| Format | Rôle |
|---|---|
| Raw Bytes | Référence d'encodage manuel |
| JSON | Format textuel |
| Avro | Format avec schéma |
| Protobuf | Format binaire typé |
| Thrift | Contrat typé et protocole explicitement choisi |

Raw Bytes est une sérialisation manuelle. Un scénario supplémentaire avec payload préencodé peut isoler le coût du transport.

## 5. Démarche globale

```mermaid
flowchart TD
    A[Grafana de production] --> B[Contraintes et charges représentatives]
    B --> C[Repository de benchmark Rust]
    C --> D[Cinq codecs]
    D --> E[Kafka]
    E --> F[Consumers Rust]
    C -. métriques .-> G[Prometheus]
    F -. métriques .-> G
    G --> H[Grafana de benchmark]
    H --> I[Analyse et résultats versionnés]
    I --> J[ADR et validation]
```

1. Observer les dashboards de production : débits, retards, erreurs et ressources disponibles.
2. Comprendre les contraintes métier et les objectifs mesurables.
3. Développer le prototype et ses tests de conformité.
4. Exécuter les benchmarks isolés des codecs et les tests Kafka de bout en bout.
5. Analyser les résultats et les compromis de maintenance, compatibilité et interopérabilité.
6. Finaliser et faire valider l'ADR.

Les données de production doivent rester protégées. Utiliser des données synthétiques représentatives et documenter les limites des métriques disponibles.

## 6. Reproductibilité

Conserver les versions des dépendances et images, les paramètres Kafka, les scénarios de charge, les caractéristiques matérielles, les commandes d'exécution et les résultats bruts. Comparer les mêmes données et conditions de transport, répéter les mesures et contrôler les erreurs. Les exécutions isolées permettent de mieux attribuer CPU et mémoire à chaque format. Les tests de compatibilité des schémas complètent les mesures de performance.

Prometheus collecte les métriques exposées par les composants instrumentés. Grafana les visualise. Les résultats exportés doivent être conservés indépendamment de la rétention Prometheus.

## 7. Critères de décision

- Débit, latence p50/p95/p99, taille des messages, CPU, mémoire, erreurs et consumer lag.
- Compatibilité des contrats, évolution des schémas, rejeu et interopérabilité.
- Complexité d'intégration, maintenance, dépendances et coût de migration.

Définir les critères et seuils avant les mesures. Aucun format n'est présumé gagnant.

## 8. Conclusion

L'ADR contient la décision et ses justifications. Le repository contient le code, les configurations, les tests et les preuves expérimentales. Cette séparation permet de reproduire les expériences, de tester de nouvelles versions et de réexaminer la décision sans transformer l'ADR en documentation d'implémentation.

Statut : démarche proposée. Aucun nouveau repository de benchmark n'a été créé par cette documentation et aucun résultat n'a été mesuré.

## Documents associés

- [023 — POC et benchmark](023-kafka-serialization-rust-poc-benchmark.md)
- [029 — Synthèse finale](029-kafka-serialization-rust-adr-synthese-finale.md)
- [030 — Raw Bytes](030-kafka-serialization-rust-raw-bytes-baseline.md)
- [031 — Pourquoi Kafka ?](031-kafka-pourquoi-utiliser-un-broker.md)
