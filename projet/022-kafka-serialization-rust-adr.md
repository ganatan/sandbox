# 022 - Sérialisation des messages Kafka avec Rust et ADR

## 1. Objectif

Investigate the various frameworks for serialization: Avro, Protobuf, Thrift, JSON.

Comparer les formats de sérialisation des messages Kafka, produire un benchmark reproductible et justifier une décision architecturale dans un ADR. Le projet Ganatan utilise ici des données fictives de films.

## 2. Architecture Decision Record

Un ADR conserve le pourquoi d'une décision : contexte, contraintes, alternatives, décision et conséquences. Le code conserve l'implémentation, l'ADR conserve le raisonnement. Un ADR accepté devenu obsolète est remplacé par un nouvel ADR, sans effacer l'historique.

Statuts possibles : Proposed, Accepted, Rejected, Deprecated, Superseded.

## 3. Kafka et sérialisation

Kafka transporte des clés et valeurs sous forme d'octets. Il ne prescrit aucun format applicatif.

```mermaid
flowchart LR
 A[Producer Rust] --> B[Serialization]
 B --> C[Kafka topic]
 C --> D[Deserialization]
 D --> E[Consumer Rust]
```

La sérialisation convertit une structure métier en octets. La désérialisation reconstruit les données. Le contrat doit préciser le format, la version, les types, les champs facultatifs et les règles de compatibilité.

## 4. Comparaison théorique

| Critère | Avro | Protobuf | Thrift | JSON |
|---|---|---|---|---|
| Encodage | Binaire ou JSON | Binaire | Selon protocole | Texte |
| Schéma | Explicite | Explicite | IDL | Facultatif |
| Taille attendue | Compacte | Compacte | Compacte en binaire | Souvent supérieure |
| Génération de code | Facultative | Habituelle | Habituelle | Facultative |
| Lisibilité | Faible en binaire | Faible | Variable | Forte |
| Crates Rust | apache-avro | prost, prost-build | thrift | serde, serde_json |
| Contrat | .avsc | .proto | .thrift | JSON Schema facultatif |

Ces caractéristiques ne constituent pas des résultats de benchmark. Les tailles et performances dépendent des données, des bibliothèques et de la configuration.

### Avro

Utilise des schémas writer et reader pour résoudre les différences entre versions. Tester notamment les valeurs par défaut et les changements de types. Un registre peut faciliter l'identification du schéma writer.

### Protobuf

Utilise des identifiants numériques de champs et une représentation binaire compacte. Ne jamais réutiliser les numéros supprimés ; les réserver. Tester la présence des champs et la conservation des champs inconnus avec la bibliothèque retenue.

### Thrift

Décrit les structures dans une IDL et propose plusieurs protocoles, notamment Binary et Compact. Fixer le protocole avant le benchmark. Évaluer la génération de code et le support Rust disponible.

### JSON

Format textuel facilement inspectable. Serde permet de sérialiser et désérialiser les structures Rust. JSON Schema peut formaliser le contrat mais sa validation nécessite une étape explicite.

## 5. Modèle commun

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize, PartialEq)]
struct MediaEvent {
    id: i64,
    name: String,
    year: i32,
    genres: Vec<String>,
    rating: Option<f64>,
}
```

```json
{"id":1000,"name":"Example movie","year":2026,"genres":["Drama"],"rating":8.5}
```

Définir des contrats équivalents dans les quatre formats, notamment pour les valeurs nulles, les listes, les entiers signés et les champs facultatifs. Vérifier l'égalité sémantique après chaque aller-retour.

## 6. Démarche en sept étapes

1. Auditer les repositories : producteurs, consommateurs, topics, formats, compression, dépendances et contrats existants.
2. Étudier les spécifications, licences, maintenance des crates et contraintes de compilation hors ligne.
3. Construire un POC Rust utilisant les mêmes données et quatre codecs.
4. Mesurer séparément le coût des codecs et le transport Kafka.
5. Tester la compatibilité des schémas et les messages invalides.
6. Étudier le besoin d'un Schema Registry et ses coûts opérationnels.
7. Rédiger un rapport d'investigation puis un ADR soumis à validation.

## 7. Organisation du POC

```text
serialization-benchmark/
├── Cargo.toml
├── Cargo.lock
├── README.md
├── build.rs
├── schemas/
│   ├── message.avsc
│   ├── message.proto
│   ├── message.thrift
│   └── message.schema.json
├── src/
│   ├── main.rs
│   ├── model.rs
│   ├── avro.rs
│   ├── protobuf.rs
│   ├── thrift.rs
│   └── json.rs
├── benches/
│   └── serialization.rs
├── tests/
│   └── compatibility.rs
├── results/
├── compose.yaml
└── docs/
    ├── investigation.md
    └── adr-serialization.md
```

Cette arborescence est une proposition, pas une application déjà implémentée. Utiliser rdkafka pour Kafka et Criterion pour les microbenchmarks si les dépendances sont disponibles.

## 8. Protocole de benchmark

Utiliser des données fictives déterministes de tailles variées. Compiler en release, figer les versions et enregistrer CPU, mémoire, OS, configuration Kafka et paramètres des codecs.

```bash
cargo test --locked
cargo bench --locked
cargo build --release --locked
podman compose up -d
```

Ces commandes supposent que le POC et compose.yaml ont été implémentés.

Tester 1 000, 10 000, 100 000 et 1 000 000 de messages. Effectuer un échauffement, plusieurs répétitions et conserver les résultats bruts. Exclure la génération des données et la journalisation des mesures de codec. Mesurer aussi le coût du framing et des allocations. Comparer les codecs sans Kafka, puis avec Kafka à configuration identique : partitions, acks, batching, linger, producteurs, consommateurs et compression. Tester sans compression puis avec une compression commune telle que zstd si disponible.

| Mesure | Unité |
|---|---|
| Taille du payload et du message encadré | octets |
| Sérialisation et désérialisation | ns ou µs |
| Débit | messages/s |
| Latence bout en bout p50, p95, p99 | ms |
| CPU | temps CPU ou % |
| Mémoire | MiB |
| Erreurs et pertes | nombre |

Pour la latence distribuée, contrôler la synchronisation des horloges ou utiliser un protocole de mesure adapté. Vérifier le nombre de messages effectivement consommés et les doublons.

## 9. Compatibilité

| Test | Producteur | Consommateur |
|---|---|---|
| Référence | V1 | V1 |
| Backward | V1 | V2 |
| Forward | V2 | V1 |
| Nouvelle version | V2 | V2 |

Tester ajout d'un champ facultatif, suppression, renommage, changement de type, évolution d'enum, données tronquées et valeurs limites. Documenter les incompatibilités plutôt que les masquer. Tester le rejeu des anciens messages conservés dans Kafka.

## 10. Schema Registry

Un registre centralise les schémas, leurs versions et les politiques de compatibilité. Il n'est pas obligatoire pour Kafka. Le Schema Registry de Confluent prend en charge Avro, Protobuf et JSON Schema ; ne pas présumer un support Thrift équivalent.

Évaluer disponibilité hors ligne, licences, intégration Rust, cache, authentification, comportement en cas d'indisponibilité, coût opérationnel et format d'encapsulation. Comparer également une gestion des contrats versionnés dans Git.

## 11. Résultats

| Format | Octets | Encode µs | Decode µs | Messages/s | p99 ms | Compatibilité |
|---|---|---|---|---|---|---|
| Avro | À mesurer | À mesurer | À mesurer | À mesurer | À mesurer | À tester |
| Protobuf | À mesurer | À mesurer | À mesurer | À mesurer | À mesurer | À tester |
| Thrift | À mesurer | À mesurer | À mesurer | À mesurer | À mesurer | À tester |
| JSON | À mesurer | À mesurer | À mesurer | À mesurer | À mesurer | À tester |

Définir les seuils et pondérations avec les parties prenantes avant les mesures. Les contraintes éliminatoires (compatibilité, licence, disponibilité des dépendances) priment sur un score global.

## 12. Modèle ADR

```markdown
# ADR - Kafka message serialization

## Status
Proposed

## Context
Describe existing formats, constraints and requirements.

## Decision drivers
Performance, compatibility, maintainability, interoperability.

## Considered options
Avro, Protobuf, Thrift, JSON.

## Evidence
Link benchmark results and compatibility tests.

## Decision
Pending investigation.

## Consequences
Describe benefits, drawbacks and operational costs.

## Migration
Describe rollout, compatibility and rollback.
```

Ne pas passer à Accepted avant validation. Prévoir une migration progressive, le rejeu des anciens messages et une stratégie de retour arrière.

## 13. Documentation officielle

- https://kafka.apache.org/documentation/
- https://avro.apache.org/docs/
- https://protobuf.dev/
- https://thrift.apache.org/
- https://www.rfc-editor.org/rfc/rfc8259
- https://json-schema.org/
- https://serde.rs/
- https://docs.rs/prost/
- https://docs.rs/apache-avro/
- https://docs.rs/thrift/
- https://docs.rs/rdkafka/

## 14. Conclusion

JSON constitue une référence de simplicité, Protobuf un candidat pour le typage et la compacité, Avro un candidat pour l'évolution des schémas et Thrift une alternative à examiner. Aucun gagnant n'est désigné sans mesures. Le livrable final doit expliquer pourquoi le choix répond aux contraintes du système, et non simplement quel format a été retenu.
