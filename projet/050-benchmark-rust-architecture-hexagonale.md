# 050 — Benchmark local HTTP et Kafka avec trois applications Rust

Cette note précise la V1 du [guide 049](049-benchmark-rust-http-kafka-clap-angular.md). Elle décrit l’architecture à implémenter. Les commandes sont des exemples d’interface cible. Les chiffres illustrent le protocole de test.

## Premier essai avec Dune

Le pilote demande au producteur d’envoyer 1 000 fois le même film à raison de 100 messages par seconde. Chaque envoi porte un numéro distinct. La phase d’émission dure environ 10 secondes. Le pilote attend ensuite que le consommateur ait traité les 1 000 numéros ou que le délai expire.

```json
{"title":"Dune","releaseDate":"2021-09-15"}
```

Le pilote génère la charge avec Tokio et Reqwest. Il joue ainsi le rôle que pourrait tenir k6 ou JMeter. Les trois exécutables Rust suffisent pour cette première version. Kafka, Prometheus et Grafana tournent sur le poste. Angular reste une option pour la V2.

```mermaid
flowchart TD
    P[Pilote Rust] -->|POST /send| A[Producteur Rust]
    A -->|HTTP POST /medias| B[Consommateur Rust]
    A -->|Publication| K[Kafka]
    K -->|Lecture| B
    P -->|Préparation et bilan| B
    P --> R[Fichiers JSON]
    M[Prometheus] -->|GET /metrics| P
    M -->|GET /metrics| A
    M -->|GET /metrics| B
    G[Grafana] -->|PromQL| M
```

Le premier appel HTTP reste identique pour tous les essais. Seul le trajet entre le producteur et le consommateur varie. Pour Kafka, la confirmation du broker indique que la publication a réussi selon le réglage des acquittements. Le pilote vérifie séparément la réception auprès du consommateur.

## Six scénarios

| Format | HTTP | Kafka | Bibliothèque Rust |
|---|---|---|---|
| JSON | http-json | kafka-json | serde_json |
| Avro | http-avro | kafka-avro | apache-avro |
| Protobuf | http-protobuf | kafka-protobuf | prost |

Chaque scénario utilise le même modèle métier et les mêmes valeurs. Charger les schémas avant la mesure. Pour Avro, encoder un enregistrement binaire avec le schéma partagé. Pour Protobuf, partager le même fichier .proto. Transporter les identifiants de campagne et de message ainsi que l’horodatage dans les en-têtes HTTP ou Kafka.

## Organisation du workspace Cargo

Chaque application expose ses entrées dans `api`, définit ses cas d’usage et ses ports sous forme de traits dans `business`, puis implémente les sorties dans `spi`. Les deux couches externes dépendent de `business`. Le fichier `main.rs` assemble les implémentations.

```text
benchmark/
├── Cargo.toml
├── Cargo.lock
├── contracts/
│   ├── media.schema.json
│   ├── media.avsc
│   └── media.proto
├── backend-benchmark/
│   ├── Cargo.toml
│   └── src/
│       ├── main.rs
│       ├── config.rs
│       ├── api/{mod.rs,cli.rs,http.rs}
│       ├── business/{mod.rs,scenario.rs,ports.rs,run.rs,report.rs}
│       └── spi/{mod.rs,load_generator.rs,consumer_client.rs,metrics.rs,results.rs}
├── backend-producer/
│   ├── Cargo.toml
│   └── src/
│       ├── main.rs
│       ├── config.rs
│       ├── api/{mod.rs,http.rs}
│       ├── business/{mod.rs,media.rs,ports.rs,send.rs}
│       └── spi/{mod.rs,http.rs,kafka.rs,json.rs,avro.rs,protobuf.rs,metrics.rs}
├── backend-consumer/
│   ├── Cargo.toml
│   └── src/
│       ├── main.rs
│       ├── config.rs
│       ├── api/{mod.rs,http.rs,kafka.rs,json.rs,avro.rs,protobuf.rs}
│       ├── business/{mod.rs,media.rs,ports.rs,receive.rs,summary.rs}
│       └── spi/{mod.rs,in_memory.rs,metrics.rs}
├── infrastructure/
│   ├── kafka/topics.md
│   ├── prometheus/prometheus.yml
│   └── grafana/benchmark.json
└── results/
```

Les accolades regroupent les fichiers d’un même dossier. Le producteur encode en sortie et le consommateur décode en entrée. Clap et Axum donnent accès au même cas d’usage du pilote. Le client Kafka utilise rdkafka. Vérifier les prérequis de compilation natifs du poste avant le premier build.

## Lancement prévu

Démarrer Kafka, Prometheus et Grafana. Vérifier le broker, le topic de test et les cibles de collecte. Depuis la racine du workspace, lancer chaque commande dans un terminal distinct, dans cet ordre.

```bash
cargo run --release -p backend-consumer
cargo run --release -p backend-producer
cargo run --release -p backend-benchmark -- run --transport kafka --format protobuf --messages 1000 --rate 100 --timeout-secs 30
```

Pour isoler l’effet du transport, relancer avec `--transport http` en conservant Protobuf. Refaire la paire avec JSON et Avro.

1. Préparer un identifiant unique par essai et attendre que le consommateur soit prêt, partitions Kafka attribuées.
2. Exécuter un échauffement avec un identifiant distinct et l’exclure des résultats.
3. Planifier un départ toutes les 10 ms pour viser 100 messages/s. Réutiliser les connexions HTTP, limiter les requêtes simultanées et compter les départs retardés ou manqués.
4. Après le dernier envoi, attendre au maximum 30 secondes. Compter une seule fois chaque numéro valide de la campagne. Signaler les doublons, les erreurs et les numéros manquants à l’expiration.
5. Sauvegarder la configuration et le bilan. Répéter chaque scénario au moins trois fois en alternant l’ordre des formats.

## Mesures et interprétation

| Mesure | Méthode |
|---|---|
| Encodage et décodage | Chronométrer chaque opération localement avec Instant |
| Latence de bout en bout | Du début de l’encodage à la fin du décodage, avec horodatages système comparables entre processus |
| Débit utile | Réceptions uniques valides divisées par la durée entre le premier départ et la dernière réception valide pour un essai complet |
| Volume utile | Somme des tailles des corps sérialisés, hors en-têtes et compression du transport |
| CPU et mémoire | Temps CPU par message et pic de mémoire résidente observé par processus |
| Fiabilité | Départs prévus, envois réels, acquittements, réceptions uniques, doublons, erreurs et absents |

Conserver moyenne, P95 et P99 sur les messages valides. Ne jamais soustraire deux valeurs Instant de processus différents. Détecter les sauts d’horloge et invalider les latences affectées. Pour un essai incomplet, publier la durée observée et le nombre de messages reçus à l’échéance.

**Exemple fictif.** Si le consommateur compte 1 000 réceptions dont 2 doublons et 998 numéros distincts valides, le taux de réussite est de 99,8 %. Deux numéros manquent encore. Le compteur brut seul aurait masqué le problème.

À 100 messages/s, les six scénarios peuvent atteindre le même débit. Comparer alors les latences et le coût CPU. Pour estimer la capacité maximale, augmenter la cadence par paliers en surveillant aussi le pilote. Sur un seul poste, les processus se partagent les mêmes ressources. Conserver les réglages Kafka, la concurrence HTTP, les versions et la révision Git avec les résultats.

## Restitution sans Excel

Grafana affiche le débit, les latences, le CPU, la mémoire, les erreurs et le retard Kafka si les métriques correspondantes sont exposées. Prometheus collecte les séries par application, transport et format. Éviter les identifiants de message dans les labels.

Le pilote écrit `results/<campagne>/configuration.json`, un fichier par scénario et répétition, puis `summary.json`. Le bilan provient des compteurs et mesures des applications pour inclure les essais plus courts que l’intervalle de collecte. En V2, Angular pourra lancer les campagnes via l’API du pilote et consulter ces résultats.
