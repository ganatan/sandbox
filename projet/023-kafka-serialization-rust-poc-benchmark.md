# 023 - POC Rust Kafka : architecture et benchmark des sérialiseurs

Complément de [022 - Investigation et ADR](022-kafka-serialization-rust-adr.md).

## 1. Objectif

Construire un repository autonome pour comparer Avro, Protobuf, Thrift et JSON avec Rust et Kafka. Produire des mesures reproductibles, un rapport technique et une proposition d'ADR. Le benchmark est un moyen de décision, non une finalité.

## 2. Architecture retenue

| Composant | Nombre |
|---|---:|
| Repository Git | 1 |
| Projet Cargo | 1 |
| Exécutable Rust | 1 |
| Broker Kafka local | 1 |
| Modèle métier | 1 |
| Sérialiseurs | 4 |
| Topics | 4 |
| Moteur de benchmark | 1 |

Mutualiser les données, le transport et les mesures. Isoler les codecs. L'exécutable peut lancer producer et consumer dans des processus distincts si nécessaire.

```mermaid
flowchart TD
 M[Modèle Rust commun] --> A[Avro]
 M --> P[Protobuf]
 M --> T[Thrift]
 M --> J[JSON]
 A --> K[Kafka]
 P --> K
 T --> K
 J --> K
 K --> C[Consumer commun]
 C --> R[Résultats JSON]
 R --> O[OpenCode]
 O --> D[Rapport et ADR proposé]
```

Le benchmark des codecs s'exécute également indépendamment de Kafka.

## 3. Repository

```text
kafka-serialization-benchmark/
├── Cargo.toml
├── Cargo.lock
├── build.rs
├── compose.yaml
├── README.md
├── AGENTS.md
├── schemas/
│   ├── message.avsc
│   ├── message.proto
│   ├── message.thrift
│   └── message.schema.json
├── src/
│   ├── main.rs
│   ├── model.rs
│   ├── producer.rs
│   ├── consumer.rs
│   ├── benchmark.rs
│   └── serialization/
│       ├── mod.rs
│       ├── avro.rs
│       ├── protobuf.rs
│       ├── thrift.rs
│       └── json.rs
├── benches/
│   └── serialization.rs
├── tests/
│   └── compatibility.rs
├── models/
│   ├── prompt.md
│   ├── report.md
│   └── adr.md
└── results/
    └── REV001/
        ├── benchmark.json
        ├── report.md
        └── adr.md
```

Les révisions permettent de conserver les résultats précédents. Aucun code applicatif n'est livré par cette documentation.

## 4. Stack

Rust, Cargo, Podman Compose, Kafka, rdkafka, apache-avro, prost, prost-build, thrift, serde, serde_json, anyhow et éventuellement Criterion. Vérifier les versions disponibles, les licences et les outils de génération de code (protoc et compilateur Thrift notamment) avant de figer Cargo.lock.

## 5. Modèle métier

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct MediaEvent {
    pub id: i64,
    pub name: String,
    pub year: i32,
    pub genres: Vec<String>,
    pub rating: Option<f64>,
}
```

Utiliser des données fictives déterministes et des contrats équivalents. Les adaptations vers les structures générées font partie du coût applicatif ; documenter séparément ce coût si nécessaire.

## 6. Interface commune

```rust
pub trait Serializer<T> {
    fn serialize(&self, value: &T) -> anyhow::Result<Vec<u8>>;
    fn deserialize(&self, bytes: &[u8]) -> anyhow::Result<T>;
}
```

Chaque module implémente Serializer<MediaEvent>. Le moteur de benchmark peut utiliser une référence dyn Serializer<MediaEvent> pour sélectionner un codec. Préparer les schémas et les codecs hors des boucles chronométrées. Vérifier les allers-retours avant toute mesure.

## 7. CLI cible

```bash
podman compose up -d
cargo run --release -- test json
cargo run --release -- test avro
cargo run --release -- test protobuf
cargo run --release -- test thrift
cargo run --release -- test all
cargo run --release -- benchmark codec
cargo run --release -- benchmark kafka
cargo run --release -- benchmark all
```

Ces commandes définissent l'interface à implémenter, elles ne sont pas encore exécutables. Ajouter des options pour le nombre de messages, le bootstrap server, le format, la compression, la graine et le répertoire de résultats.

## 8. Topics Kafka

| Topic | Format |
|---|---|
| benchmark.json | JSON |
| benchmark.avro | Avro |
| benchmark.protobuf | Protobuf |
| benchmark.thrift | Thrift |

Créer les topics avec des configurations identiques, par exemple une partition et un facteur de réplication de 1 pour un POC local. Utiliser des groupes de consommateurs isolés par exécution, attendre leur assignation avant de produire et identifier les messages de chaque run. Ne pas compter les anciens messages. Attendre les confirmations de livraison et vérifier les messages reçus, les erreurs et les doublons.

## 9. Trois niveaux de validation

### Niveau 1 : codecs sans Kafka

Mesurer la taille des payloads, le temps d'encodage et de décodage. Vérifier les résultats décodés. Utiliser le mode release, un échauffement, plusieurs répétitions et des données identiques. Ne pas inclure la génération des données dans le chronométrage.

### Niveau 2 : transport Kafka

Mesurer le débit bout en bout, de la production à la réception et désérialisation. Fixer acks, batching, linger, partitions, compression et concurrence. Exécuter les formats successivement, varier l'ordre entre répétitions et ne pas mélanger les mesures de codecs et de transport. Commencer sans compression puis tester une compression identique si utile.

### Niveau 3 : compatibilité

Tester V1 vers V1, V1 vers V2, V2 vers V1 et V2 vers V2. Tester les champs facultatifs, les valeurs par défaut, les champs inconnus et les messages invalides. Documenter les incompatibilités et les contraintes de migration.

## 10. Benchmark minimal

Commencer avec quatre métriques : taille du message en octets, temps de sérialisation en microsecondes, temps de désérialisation en microsecondes et débit Kafka en messages par seconde.

Tester plusieurs tailles de messages et commencer avec 1 000 puis 10 000 messages. Augmenter le volume si nécessaire. Ajouter p95/p99, CPU et mémoire uniquement si les besoins le justifient.

Une différence mesurable n'est pas forcément significative pour les besoins du système. Un benchmark local à un broker ne démontre pas les performances d'un cluster de production.

## 11. Contrat de résultats

Exemple de structure JSON initiale, sans mesures inventées :

```json
{
  "runId": "REV001",
  "status": "not_run",
  "configuration": {
    "messageCount": 10000,
    "partitions": 1,
    "compression": "none"
  },
  "results": []
}
```

Chaque résultat doit contenir le format, les versions, les paramètres, les mesures et leurs unités, les répétitions, les erreurs et les nombres de messages envoyés et reçus. Enregistrer aussi le commit Git, l'environnement matériel et logiciel. Conserver les données brutes.

## 12. OpenCode

Rust produit benchmark.json. OpenCode lit ce fichier, les tests, les contrats et les modèles documentaires.

Prompt proposé pour models/prompt.md :

```text
Analyze the source code, schema contracts, compatibility tests and benchmark results.
Generate report.md and adr.md in English.
Use only measured values from the provided results.
Distinguish facts, assumptions and missing evidence.
Compare performance, compatibility, maintainability and operational complexity.
Do not invent measurements or select a winner without sufficient evidence.
Keep the ADR status Proposed until human approval.
```

Le rapport présente les faits ; l'ADR explique le pourquoi de la décision. Les critères non quantitatifs doivent aussi être évalués : maintenance, licences, interopérabilité, disponibilité des dépendances et évolution des schémas.

## 13. Plan de réalisation

1. Créer le repository et le projet Cargo.
2. Démarrer Kafka via Podman Compose.
3. Définir le modèle et les contrats.
4. Implémenter JSON comme référence.
5. Implémenter Avro, Protobuf et Thrift.
6. Valider les allers-retours et les erreurs.
7. Mutualiser producer et consumer.
8. Implémenter le benchmark des codecs.
9. Implémenter le benchmark Kafka.
10. Tester la compatibilité des versions.
11. Exporter les résultats JSON.
12. Générer le rapport et l'ADR proposé avec OpenCode.
13. Faire valider la décision.

## 14. Critères de réussite

- Les quatre codecs transmettent les mêmes données métier.
- Les mesures sont reproductibles et les erreurs visibles.
- Les tests de compatibilité sont documentés.
- Les résultats ne sont pas inventés.
- L'ADR justifie le choix selon les contraintes réelles, pas seulement la vitesse.

Ne pas ajouter Grafana, Prometheus, Kubernetes ou Schema Registry dans le MVP sauf nécessité démontrée. Le choix du format reste ouvert.

**Rust mesure. OpenCode analyse. L'architecte décide.**
