# 047 — Kafka en Rust, du POST aux Consumer Groups et aux offsets

17 décembre 2026 · Suite du [document 046 sur les contrats et la génération de code](046-apicurio-rust-dto-rest-kafka.md)

## 1. Qui doit recevoir le film ?

Quand Angular envoie un film à l’API Media, BoxOffice et Statistiques doivent tous les deux le traiter. Si on démarre une deuxième instance de BoxOffice pour absorber la charge, les deux instances doivent se partager les films.

On choisit donc un `group.id` par traitement indépendant. Toutes les instances qui se répartissent ce traitement utilisent le même identifiant.

## 2. Du POST au topic

Angular envoie une requête à l’API Media.

```http
POST /medias HTTP/1.1
Content-Type: application/json
X-Correlation-ID: abc-123

{
  "title": "Dune",
  "releaseDate": "2021-09-15"
}
```

Axum désérialise le JSON en `MediaInput`. Le service crée le film, lui attribue l’identifiant 1001 et construit l’événement `MediaCreated`. Le producer sérialise cet événement en Protobuf et le publie sur `media.created`.

| Élément | Exemple | Origine |
|---|---|---|
| Topic | `media.created` | Destination choisie par le producer |
| Key | `1001` | Identifiant stable du film |
| Header | `correlation-id = abc-123` | Contexte de la requête HTTP |
| Value | `MediaCreated` encodé en Protobuf | Producer |
| Partition | 0 | Choix explicite ou partitionneur du producer |
| Offset | 42 | Broker lors de l’écriture |

Le producer publie une seule fois quel que soit le nombre de groupes. La confirmation d’écriture par Kafka ne dit rien sur l’avancement de BoxOffice.

## 3. Répartition des partitions

Le topic possède deux partitions. Voici une attribution possible avec les groupes de consommateurs classiques.

```mermaid
flowchart TD
    API["API Media · Producer"] --> T["media.created"]
    T --> P0["Partition 0"]
    T --> P1["Partition 1"]
    subgraph B["group.id = boxoffice"]
        B1["BoxOffice A"]
        B2["BoxOffice B"]
    end
    subgraph S["group.id = statistiques"]
        S1["Statistiques A"]
    end
    P0 --> B1
    P1 --> B2
    P0 --> S1
    P1 --> S1
```

Dune se trouve dans la partition 0. BoxOffice A et Statistiques A le lisent chacun de leur côté. BoxOffice B lit la partition 1.

- Avec 1 000 événements répartis en 600 et 400, les instances BoxOffice lisent respectivement 600 et 400 événements et Statistiques en lit 1 000, hors relectures.
- Une troisième instance BoxOffice reste sans partition si le groupe ne lit que ce topic.
- L’ordre de lecture est défini dans chaque partition. Les offsets de deux partitions ne permettent pas de reconstituer un ordre global.

## 4. Où reprendre après un arrêt ?

Supposons que la partition 0 contienne les événements suivants.

| Offset | Film | BoxOffice | Statistiques |
|---:|---|---|---|
| 41 | Avatar | Traité | Traité |
| 42 | Dune | Traité | À traiter |
| 43 | Interstellar | À traiter | À traiter |

L’offset du message Dune reste 42 pour tous. Chaque groupe valide séparément la position à laquelle il souhaite reprendre. Cette opération s’appelle le **commit**.

| Groupe | Topic | Partition | Offset validé | Prochain film à la reprise |
|---|---|---:|---:|---|
| `boxoffice` | `media.created` | 0 | 43 | Interstellar |
| `statistiques` | `media.created` | 0 | 42 | Dune |

La position de lecture en mémoire peut déjà avoir avancé au-delà du dernier commit. Après un redémarrage, la position validée sert de point de reprise si elle est toujours disponible. La lecture et le commit laissent les événements dans le topic, soumis à sa politique de conservation.

## 5. Comment le consumer reste en écoute en Rust

Extrait pour un traitement séquentiel avec Tokio, `rdkafka` et `prost`. Le projet fournit le DTO Protobuf généré `MediaCreated` et la fonction asynchrone `boxoffice_service`. Le payload contient directement les octets Protobuf, sans enveloppe de registre.

```rust
use prost::Message as ProstMessage;
use rdkafka::consumer::{CommitMode, Consumer, StreamConsumer};
use rdkafka::{ClientConfig, Message};

pub async fn consume() -> anyhow::Result<()> {
    let consumer: StreamConsumer = ClientConfig::new()
        .set("bootstrap.servers", "localhost:9092")
        .set("group.id", "boxoffice")
        .set("enable.auto.commit", "false")
        .set("auto.offset.reset", "earliest")
        .create()?;

    consumer.subscribe(&["media.created"])?;

    loop {
        let message = consumer.recv().await?;
        let bytes = message.payload()
            .ok_or_else(|| anyhow::anyhow!("Payload absent"))?;
        let event = MediaCreated::decode(bytes)?;

        boxoffice_service(event).await?;
        consumer.commit_message(&message, CommitMode::Sync)?;
    }
}
```

1. `subscribe` déclare les topics à lire. Le groupe répartit les partitions entre ses membres.
2. La bibliothèque récupère les messages auprès des brokers. `recv().await` attend un message disponible.
3. Le consumer décode le payload et attend la réussite du traitement métier.
4. Pour Dune, `commit_message` valide la position 43 sur la partition 0 du groupe `boxoffice`.

Le réglage `earliest` s’applique en l’absence d’offset valide. Relancer le même groupe avec cette option ne remet pas systématiquement la lecture au début.

## 6. Que se passe-t-il en cas de panne ?

Si BoxOffice A tombe en panne, le groupe réattribue la partition 0 à BoxOffice B lors du rééquilibrage (*rebalance*). Le groupe Statistiques conserve ses propres positions.

| Moment de la panne | Conséquence pour BoxOffice |
|---|---|
| Avant l’écriture en base de Dune | Reprise à 42 si le dernier commit vaut 42 |
| Après l’écriture en base, avant le commit Kafka | Dune peut être retraité |
| Après le commit réussi de la position 43 | Reprise à Interstellar |

Pour éviter de compter deux fois le même film, le service peut enregistrer un identifiant unique d’événement dans la même transaction PostgreSQL que la mise à jour métier. Cette précaution est particulièrement utile pour les compteurs.

Dans l’extrait, une erreur interrompt la boucle. Un message illisible peut donc bloquer la progression à chaque redémarrage. En production, définir une stratégie de reprise et d’isolement des messages invalides. Le commit synchrone par message simplifie l’exemple mais bloque le thread pendant la confirmation. Pour un benchmark, préciser la stratégie de commit et la conserver entre les formats.

## 7. Contrats et exécution

| Question | Où trouver la réponse ? |
|---|---|
| Quels champs reçoit le POST ? | Schéma de `MediaInput` dans OpenAPI ou référencé par celui-ci |
| Quels champs transporte l’événement ? | Schéma Protobuf de `MediaCreated` partagé entre producer et consumer |
| Quel topic, quels headers et quelles opérations ? | Contrat AsyncAPI et bindings Kafka |
| Quelles instances se partagent le travail ? | Configuration `group.id` des consumers |
| Quelle instance lit chaque partition actuellement ? | Attribution dynamique du groupe |
| Où chaque groupe doit-il reprendre ? | Offsets validés par groupe, topic et partition |

**Règle pratique** — Pour accélérer BoxOffice, ajouter une instance au groupe `boxoffice` tant que des partitions peuvent être réparties. Pour lancer un traitement indépendant, créer un autre groupe et choisir sa position initiale.

## Références

- [Apache Kafka — groupes, partitions et positions du consommateur](https://kafka.apache.org/26/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)
- [rust-rdkafka — Consumer et commit_message](https://docs.rs/rdkafka/latest/rdkafka/consumer/trait.Consumer.html)
- [rust-rdkafka — StreamConsumer et recv](https://docs.rs/rdkafka/latest/rdkafka/consumer/struct.StreamConsumer.html)
