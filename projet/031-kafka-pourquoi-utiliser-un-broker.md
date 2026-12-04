# 031 — Pourquoi utiliser Kafka ?

## 1. Objectif

Comprendre pourquoi introduire Kafka entre des applications indépendantes plutôt que de les faire communiquer directement. Cette question précède le choix du format de sérialisation.

## 2. Communication directe

```mermaid
flowchart TD
    A[Application A] -->|HTTP| B[Application B]
    A -->|HTTP| C[Application C]
    A -->|HTTP| D[Application D]
```

A doit connaître les destinations, leurs contrats et gérer les indisponibilités, délais, reprises et éventuelles duplications. HTTP peut également être utilisé de manière asynchrone, mais la persistance et le rejeu nécessitent des mécanismes supplémentaires.

Pour un échange simple avec réponse immédiate, une API REST ou gRPC peut être suffisante.

## 3. Communication avec Kafka

```mermaid
flowchart TD
    A[Producer Rust] --> K[Kafka - Topic]
    K --> B[Consumer Rust - Groupe B]
    K --> C[Consumer Rust - Groupe C]
    K --> D[Consumer Rust - Groupe D]
```

Kafka est une plateforme distribuée de streaming événementiel. Un topic est divisé en partitions, chacune constituant un journal ordonné. Le producer publie des messages sans connaître les consumers. Chaque groupe indépendant peut lire les mêmes événements et suivre sa progression par partition grâce aux offsets.

La lecture ne supprime pas les messages. Leur disponibilité dépend des politiques de rétention et éventuellement de compaction.

## 4. Les sept bénéfices

| Principe | Bénéfice | Limite |
|---|---|---|
| Découplage | Le producer ignore les destinations | Contrat métier partagé nécessaire |
| Asynchronisme | Pas d'attente du traitement métier | Pas de réponse métier immédiate |
| Persistance | Conservation des événements | Rétention limitée par configuration |
| Résilience | Reprise après interruption | Dépend des offsets et de la disponibilité des données |
| Scalabilité | Parallélisation par partitions | Ordre garanti uniquement dans une partition |
| Distribution | Plusieurs groupes indépendants | Coût supplémentaire de lecture |
| Rejeu | Retraitement des événements conservés | Effets métier à rendre idempotents |

## 5. Exemple de différence de débit

| Composant | Débit théorique | Accumulation de retard |
|---|---:|---:|
| Producer A | 1 000 msg/s | — |
| Consumer B | 1 000 msg/s | 0 msg/s |
| Consumer C | 600 msg/s | 400 msg/s |
| Consumer D | 800 msg/s | 200 msg/s |

Après 60 secondes à débits constants, C accumule 24 000 messages de retard et D 12 000. Kafka absorbe temporairement ces différences, sous réserve de capacité de stockage et de rétention suffisantes. Un déficit permanent de capacité nécessite une correction : optimisation, parallélisation ou limitation du débit entrant.

Le consumer lag représente généralement l'écart entre la fin du journal et les offsets consommés ou commités selon la métrique utilisée. Il ne garantit pas à lui seul que le traitement métier est terminé.

## 6. Partitions, groupes et garanties

Dans un groupe classique, une partition est attribuée à au plus un consumer actif à un instant donné. Plusieurs partitions permettent de répartir le travail. Des groupes différents peuvent lire indépendamment les mêmes événements. Une clé de partitionnement stable peut préserver l'ordre relatif des événements associés à une même entité, sous réserve de la stratégie de partitionnement.

La durabilité dépend notamment de la réplication, des paramètres acks et min.insync.replicas. Les reprises peuvent entraîner des doublons : prévoir l'idempotence. Les transactions Kafka peuvent fournir des garanties exactement-une-fois dans certains pipelines Kafka, mais ne garantissent pas automatiquement l'unicité des effets sur une base externe.

## 7. Quand ne pas utiliser Kafka ?

| Critère | API directe | Kafka |
|---|---|---|
| Réponse immédiate | Naturelle | Nécessite un mécanisme complémentaire |
| Infrastructure | Généralement plus simple | Brokers, stockage, supervision |
| Rejeu | À construire | Possible dans la fenêtre de conservation |
| Distribution à plusieurs consommateurs | À organiser | Groupes indépendants |
| Débogage | Généralement plus direct | Traçabilité distribuée |

Kafka est pertinent lorsque les besoins de diffusion, persistance, rejeu, découplage temporel ou débit justifient son coût opérationnel. Une file de messages classique peut aussi suffire pour distribuer des tâches sans besoin de journal rejouable. Le choix dépend des exigences, pas du nombre de services à lui seul.

## 8. Trois responsabilités distinctes

```mermaid
flowchart LR
    A[Objet métier Rust] --> B[Sérialisation]
    B --> C[Kafka]
    C --> D[Désérialisation]
    D --> E[Traitement métier]
    A -. métriques .-> P[Prometheus]
    C -. métriques via instrumentation .-> P
    E -. métriques .-> P
    P --> G[Grafana]
```

- Kafka : transport, conservation et distribution des événements.
- Sérialisation : représentation des données et contrat d'échange.
- Prometheus et Grafana : collecte et visualisation des mesures.

Kafka transporte des octets et n'impose pas de format métier. Les cinq pistes du benchmark sont Raw Bytes (encodage manuel), JSON, Avro, Protobuf et Thrift.

## 9. Conséquences pour l'ADR

L'ADR de sérialisation doit documenter Kafka comme contexte architectural existant, sans présumer que son adoption est à redécider. Si la pertinence de Kafka doit être évaluée, un ADR distinct comparera les alternatives de transport selon les exigences métier.

Exploiter les dashboards de production pour identifier les débits, tailles de messages si disponibles, retards, erreurs et ressources. Reproduire ensuite des charges représentatives dans le prototype Rust/Kafka/Prometheus/Grafana. Ne pas confondre coût du codec et coût du transport. Aucun résultat de performance ne doit être inventé.

## 10. Conclusion

Kafka découple les applications dans l'espace et dans le temps. La sérialisation leur fournit une représentation commune des données. L'observabilité permet de vérifier leur comportement réel.

Les chiffres de cette documentation sont des exemples théoriques, pas des mesures de production.

## Documents associés

- [029 — Synthèse finale ADR](029-kafka-serialization-rust-adr-synthese-finale.md)
- [030 — Raw Bytes et sérialisation](030-kafka-serialization-rust-raw-bytes-baseline.md)
