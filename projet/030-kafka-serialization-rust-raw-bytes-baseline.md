# 030 — Kafka, Rust : octets bruts et sérialisation

## 1. Pourquoi sérialiser ?

Kafka transporte des clés et valeurs sous forme d'octets. Il ne connaît ni les structures Rust ni leur signification métier. Si les données sont déjà disponibles sous forme binaire, elles peuvent être transmises directement sans réencodage. Si elles sont structurées en mémoire, il faut définir leur représentation transmissible. Cette opération est la sérialisation.

## 2. Sérialisation manuelle en Rust

```rust
#[derive(Debug, PartialEq, Eq)]
struct Track {
    id: u32,
    speed: u32,
}

fn encode(track: &Track) -> [u8; 8] {
    let mut bytes = [0; 8];
    bytes[..4].copy_from_slice(&track.id.to_le_bytes());
    bytes[4..].copy_from_slice(&track.speed.to_le_bytes());
    bytes
}

fn decode(bytes: &[u8]) -> Option<Track> {
    if bytes.len() != 8 {
        return None;
    }
    Some(Track {
        id: u32::from_le_bytes(bytes[..4].try_into().ok()?),
        speed: u32::from_le_bytes(bytes[4..].try_into().ok()?),
    })
}

fn main() {
    let track = Track { id: 42, speed: 100 };
    let payload = encode(&track);
    assert_eq!(decode(&payload), Some(track));
}
```

Payload hexadécimal : `2A 00 00 00 64 00 00 00`. Taille : 8 octets, hors enveloppe Kafka. Le producer transmet ce payload et le consumer appelle `decode`.

## 3. Le contrat implicite

| Position | Type | Signification |
|---|---|---|
| 0–3 | u32 little-endian | Identifiant |
| 4–7 | u32 little-endian | Vitesse en km/h |

Le consumer doit connaître les positions, types, unités, ordre des octets et règles de validation. Un changement de structure peut casser les anciens consumers. Copier directement la mémoire d'une structure Rust n'est pas une solution portable : alignement, padding, pointeurs et représentation mémoire peuvent varier.

## 4. Pourquoi utiliser un format standard ?

| Format | Contrat | Compromis |
|---|---|---|
| Raw Bytes | Manuel | Contrôle maximal, maintenance à notre charge |
| JSON | Noms et types JSON, schéma optionnel | Lisibilité, taille variable |
| Avro | Schéma d'écriture et de lecture | Résolution des schémas, encodage compact |
| Protobuf | Schéma et numéros de champs | Évolution encadrée, encodage compact |
| Thrift | IDL et protocole choisi | Contrat typé, plusieurs protocoles |

Un registre de schémas est une option d'architecture, pas une obligation de Kafka. Les formats standard ne dispensent pas de définir les unités et règles métier ni de tester la compatibilité.

## 5. Ajouter une cinquième piste au benchmark

```mermaid
flowchart TD
    A[Objet métier Rust] --> B[Raw Bytes]
    A --> C[JSON]
    A --> D[Avro]
    A --> E[Protobuf]
    A --> F[Thrift]
    B --> K[Kafka]
    C --> K
    D --> K
    E --> K
    F --> K
    K --> G[Consumers Rust]
    G --> P[Prometheus]
    P --> H[Grafana]
```

Raw Bytes constitue une référence expérimentale de sérialisation manuelle, et non une absence de sérialisation. Un test supplémentaire avec payload préencodé peut isoler le coût du transport Kafka.

## 6. Protocole expérimental

- Exploiter les métriques disponibles dans Grafana de production pour définir des charges représentatives, sans exporter de données sensibles.
- Utiliser les mêmes objets métier et distributions de valeurs pour les cinq formats.
- Fixer les paramètres Kafka : partitions, réplication, acks, batching, compression, concurrence et taille des files.
- Tester séparément les codecs et la chaîne Kafka complète. Prévoir échauffement, répétitions et validation des objets décodés.
- Mesurer taille du payload, débit, latences p50/p95/p99, CPU, mémoire, erreurs et lag. Distinguer latence codec et latence de bout en bout ; synchroniser les horloges si les processus sont sur des machines distinctes.
- Tester les évolutions de contrat : ajout de champ, anciens et nouveaux consumers, messages invalides et rejeu des messages historiques.
- Documenter les versions, protocoles Thrift, enveloppes éventuelles de registre de schémas et paramètres de compression.

## 7. Observabilité

Métriques proposées : `benchmark_messages_total`, `benchmark_payload_bytes`, `benchmark_encode_duration_seconds`, `benchmark_decode_duration_seconds`, `benchmark_end_to_end_duration_seconds`, `benchmark_errors_total`. Utiliser un label `format` à cardinalité bornée. Les durées et tailles peuvent être des histogrammes, les volumes et erreurs des compteurs. Mesurer CPU et mémoire par processus ou conteneur ; isoler les exécutions si nécessaire pour attribuer les ressources à chaque format.

Grafana compare les cinq solutions. Aucun résultat chiffré n'est présumé avant exécution.

## 8. Conséquence pour l'ADR

La question n'est plus seulement : quel format choisir parmi JSON, Avro, Protobuf et Thrift ? Elle devient : quel bénéfice apporte un format standard par rapport à un encodage binaire maison, compte tenu des performances, de l'interopérabilité, de la maintenance et de l'évolution des contrats ?

Le format manuel peut être pertinent pour un contrat stable et maîtrisé. Un format standard peut être préférable lorsque plusieurs équipes et langages partagent des contrats évolutifs. La décision doit reposer sur les mesures et les contraintes réelles, pas sur une préférence préalable.

Statut : proposition d'expérimentation. Exemple Rust illustratif non exécuté dans le cadre de cette documentation. Aucun benchmark réalisé.

## Documents associés

- [027 — Pourquoi sérialiser ?](027-kafka-serialisation-pourquoi-et-alternative-minimale.md)
- [028 — Grafana et Prometheus](028-kafka-serialization-rust-adr-grafana-prometheus.md)
- [029 — Synthèse finale](029-kafka-serialization-rust-adr-synthese-finale.md)
