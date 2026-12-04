# 033 — Kafka : cinq démonstrations Rust et un benchmark commun

## 1. Objectif

Cinq applications pour comprendre et valider, une application pour comparer, un ADR pour décider. Un seul repository Rust Workspace centralise les six exécutables et leurs bibliothèques réutilisables.

## 2. Cinq applications de démonstration

| Application | Objectif |
|---|---|
| raw-bytes | Comprendre l'encodage binaire manuel |
| json | Comprendre la représentation textuelle |
| avro | Comprendre les schémas et leur résolution |
| protobuf | Comprendre les messages typés et numéros de champs |
| thrift | Comprendre l'IDL et le protocole de sérialisation choisi |

Chaque démonstration utilise un modèle métier commun, encode un message, le publie dans Kafka, le consomme, le décode et vérifie son égalité avec l'objet initial. Prévoir des tests de messages invalides et de compatibilité lorsque pertinent. Les démonstrations sont indépendamment exécutables et restent minimalistes. Elles ne servent pas à établir un classement de performance.

## 3. Application commune de benchmark

```mermaid
flowchart TD
    A[Modèle métier commun] --> B[Raw Bytes]
    A --> C[JSON]
    A --> D[Avro]
    A --> E[Protobuf]
    A --> F[Thrift]
    B --> K[Kafka]
    C --> K
    D --> K
    E --> K
    F --> K
    K --> R[Consumer Rust et validation]
    A -. métriques .-> P[Prometheus]
    R -. métriques .-> P
    P --> G[Grafana]
```

Le benchmark réutilise exactement les mêmes bibliothèques de codecs que les démonstrations. Il sélectionne un format, génère des données reproductibles, exécute les scénarios et expose les métriques. Les producteurs et consommateurs peuvent fonctionner dans des processus distincts. Les mesures de codecs isolés complètent les mesures Kafka de bout en bout.

## 4. Arborescence proposée

```text
kafka-serialization-benchmark/
├── Cargo.toml
├── Cargo.lock
├── README.md
├── compose.yaml
├── crates/
│   ├── common/
│   │   ├── Cargo.toml
│   │   └── src/lib.rs
│   ├── raw-bytes/
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs
│   │       └── main.rs
│   ├── json/
│   ├── avro/
│   ├── protobuf/
│   ├── thrift/
│   └── benchmark/
│       ├── Cargo.toml
│       ├── benches/
│       └── src/
│           ├── main.rs
│           ├── config.rs
│           ├── producer.rs
│           ├── consumer.rs
│           └── metrics.rs
├── schemas/
├── prometheus/
├── grafana/
├── scripts/
├── results/
└── docs/
```

Les quatre autres crates de codecs suivent la même organisation que raw-bytes. Les schémas et éventuels scripts de génération sont versionnés. Le crate common fournit le modèle métier, les interfaces et les utilitaires partagés. Chaque crate de codec dépend de common ; benchmark dépend de common et des cinq bibliothèques. Éviter les dépendances circulaires.

## 5. Workspace Cargo

```toml
[workspace]
resolver = "2"
members = [
    "crates/common",
    "crates/raw-bytes",
    "crates/json",
    "crates/avro",
    "crates/protobuf",
    "crates/thrift",
    "crates/benchmark",
]
```

Exemple de contrat commun possible, avec un type Track défini dans common :

```rust
pub trait Codec {
    type Error;

    fn encode(&self, value: &Track) -> Result<Vec<u8>, Self::Error>;
    fn decode(&self, bytes: &[u8]) -> Result<Track, Self::Error>;
}
```

Le benchmark peut utiliser une fonction générique par codec et sélectionner le format par un match. Le contrat Vec impose une allocation potentielle : si la réutilisation de buffers est étudiée, définir un scénario distinct et équitable.

## 6. Commandes proposées

```bash
podman compose up -d
cargo test --workspace
cargo run -p raw-bytes
cargo run -p json
cargo run -p avro
cargo run -p protobuf
cargo run -p thrift
```

```bash
cargo run --release -p benchmark -- --format raw-bytes
cargo run --release -p benchmark -- --format json
cargo run --release -p benchmark -- --format avro
cargo run --release -p benchmark -- --format protobuf
cargo run --release -p benchmark -- --format thrift
```

Ces commandes définissent une interface cible à implémenter. Le démarrage de Kafka et la disponibilité des topics doivent être vérifiés avant les tests. Les démonstrations peuvent utiliser des topics dédiés pour éviter de mélanger les formats.

## 7. Protocole expérimental

- Observer les dashboards de production et définir des charges synthétiques représentatives.
- Fixer les paramètres Kafka, les données, le matériel et les versions des bibliothèques.
- Exécuter les formats successivement, en mode release, avec échauffement et répétitions ; varier l'ordre des essais pour limiter les biais temporels.
- Comparer taille des payloads, temps d'encodage et décodage, débit, latences p50/p95/p99, CPU, mémoire, erreurs et lag.
- Vérifier les messages décodés et la compatibilité des contrats.
- Exporter les résultats et les paramètres dans results/ ; référencer le commit correspondant dans l'ADR.

Une exécution simultanée des cinq formats est un scénario complémentaire de contention, pas le benchmark de référence.

## 8. Périmètre Redis

Redis est mentionné dans le contexte architectural. Il reste exclu des mesures initiales pour isoler le coût des codecs et du transport Kafka. Un troisième niveau facultatif Rust + Kafka + Redis pourra reproduire une chaîne métier représentative si nécessaire. Son rôle réel doit être confirmé dans les services existants.

## 9. Livrables

| Livrable | Quantité | Responsabilité |
|---|---:|---|
| ADR | 1 | Justifier la décision |
| Repository Cargo Workspace | 1 | Centraliser les preuves |
| Démonstrations | 5 | Comprendre et valider |
| Benchmark | 1 | Comparer |
| Bibliothèque commune | 1 | Mutualiser le modèle et les interfaces |
| Bibliothèques de codecs | 5 | Réutiliser les implémentations |
| Infrastructure Kafka | 1 | Transporter |
| Prometheus | 1 | Collecter les métriques |
| Grafana | 1 | Visualiser |

## 10. Conclusion

Cette organisation sépare pédagogie, validation fonctionnelle, expérimentation et décision architecturale. Elle affine l'arborescence proposée dans le document 032, sans modifier ce dernier. Les résultats du benchmark et les critères de maintenance et d'évolution des contrats permettront de finaliser l'ADR.

Statut : architecture proposée. Aucun code ni repository de benchmark n'a été créé ou exécuté dans le cadre de cette documentation.

## Documents associés

- [030 — Raw Bytes](030-kafka-serialization-rust-raw-bytes-baseline.md)
- [031 — Pourquoi Kafka ?](031-kafka-pourquoi-utiliser-un-broker.md)
- [032 — ADR et repository de benchmark](032-kafka-serialization-adr-repository-benchmark.md)
