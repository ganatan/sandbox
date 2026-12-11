# 038 — AsyncAPI : génération de la couche de communication Rust Kafka

## 1. Objectif

Appliquer à Kafka la philosophie Contract First d'OpenAPI : générer non seulement les DTO, mais aussi les mécanismes de communication. Exemple JSON sans Schema Registry, avec deux applications Rust.

## 2. Contrat AsyncAPI

```yaml
asyncapi: 3.0.0
info:
  title: Country Events
  version: 1.0.0
servers:
  local:
    host: localhost:9092
    protocol: kafka
channels:
  countries:
    address: countries
    messages:
      country:
        $ref: '#/components/messages/Country'
operations:
  publishCountry:
    action: send
    channel:
      $ref: '#/channels/countries'
  consumeCountry:
    action: receive
    channel:
      $ref: '#/channels/countries'
    bindings:
      kafka:
        groupId:
          type: string
          enum:
            - country-consumers
components:
  messages:
    Country:
      contentType: application/json
      payload:
        type: object
        properties:
          id:
            type: integer
            format: int32
          name:
            type: string
        required:
          - id
          - name
```

Le contrat décrit ici les deux opérations pour servir de source commune au générateur. En AsyncAPI 3, les opérations sont exprimées du point de vue de l'application décrite ; pour documenter séparément les deux services, on peut produire deux documents référençant les mêmes messages et canaux.

## 3. Architecture

```text
asyncapi.yaml
    |
AsyncAPI Generator + template Rust personnalisé
    |
    +-- DTO Country
    +-- CountryProducer
    +-- CountryConsumer
    |
Applications Rust : logique métier
```

## 4. DTO généré — generated/country.rs

```rust
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
pub struct Country {
    pub id: i32,
    pub name: String,
}
```

## 5. Producteur généré — generated/producer.rs

```rust
use rdkafka::ClientConfig;
use rdkafka::producer::{FutureProducer, FutureRecord};
use std::time::Duration;

use super::country::Country;

pub struct CountryProducer {
    producer: FutureProducer,
}

impl CountryProducer {
    pub fn new(brokers: &str) -> Result<Self, Box<dyn std::error::Error>> {
        let producer = ClientConfig::new()
            .set("bootstrap.servers", brokers)
            .create()?;

        Ok(Self { producer })
    }

    pub async fn publish_country(
        &self,
        country: &Country,
    ) -> Result<(), Box<dyn std::error::Error>> {
        let payload = serde_json::to_vec(country)?;
        let key = country.id.to_string();

        self.producer
            .send(
                FutureRecord::to("countries")
                    .key(&key)
                    .payload(&payload),
                Duration::from_secs(5),
            )
            .await
            .map_err(|(error, _)| error)?;

        Ok(())
    }
}
```

## 6. Consommateur généré — generated/consumer.rs

```rust
use rdkafka::ClientConfig;
use rdkafka::consumer::{CommitMode, Consumer, StreamConsumer};
use rdkafka::message::BorrowedMessage;
use rdkafka::Message;

use super::country::Country;

pub struct CountryConsumer {
    consumer: StreamConsumer,
}

impl CountryConsumer {
    pub fn new(brokers: &str) -> Result<Self, Box<dyn std::error::Error>> {
        let consumer: StreamConsumer = ClientConfig::new()
            .set("bootstrap.servers", brokers)
            .set("group.id", "country-consumers")
            .set("auto.offset.reset", "earliest")
            .set("enable.auto.commit", "false")
            .create()?;

        consumer.subscribe(&["countries"])?;

        Ok(Self { consumer })
    }

    pub async fn consume_country(
        &self,
    ) -> Result<(Country, BorrowedMessage<'_>), Box<dyn std::error::Error>> {
        let message = self.consumer.recv().await?;
        let payload = message.payload().ok_or("Missing payload")?;
        let country = serde_json::from_slice(payload)?;

        Ok((country, message))
    }

    pub fn commit(
        &self,
        message: &BorrowedMessage<'_>,
    ) -> Result<(), Box<dyn std::error::Error>> {
        self.consumer.commit_message(message, CommitMode::Sync)?;
        Ok(())
    }
}
```

## 7. Applications métier

Producteur :

```rust
mod generated;

use generated::country::Country;
use generated::producer::CountryProducer;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let producer = CountryProducer::new("localhost:9092")?;

    let country = Country {
        id: 1,
        name: "France".to_string(),
    };

    producer.publish_country(&country).await?;

    Ok(())
}
```

Consommateur :

```rust
mod generated;

use generated::consumer::CountryConsumer;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let consumer = CountryConsumer::new("localhost:9092")?;

    loop {
        let (country, message) = consumer.consume_country().await?;
        println!("{:?}", country);
        consumer.commit(&message)?;
    }
}
```

Chaque application déclare dans generated/mod.rs les modules nécessaires : country et producer, ou country et consumer. Dépendances : serde avec derive, serde_json, rdkafka, tokio avec macros et rt-multi-thread.

Le commit synchrone après traitement illustre une consommation séquentielle avec possibilité de doublons. Une application réelle doit gérer les erreurs, les reprises et l'idempotence. Une API générée plus élaborée pourrait masquer BorrowedMessage derrière un objet d'acquittement.

## 8. Génération

AsyncAPI Generator accepte des templates personnalisés. Le template Rust/Kafka reste à développer et doit extraire les informations du contrat pour produire les fichiers Rust.

```bash
asyncapi generate fromTemplate asyncapi.yaml ./rust-kafka-template -o ./generated
```

Cette commande suppose que le template existe. Modelina est également à étudier pour la génération des modèles, sous réserve de la prise en charge Rust et des formats nécessaires.

Le choix de la clé Kafka, les timeouts, la stratégie de commit, les retries et la configuration des environnements ne sont pas tous déterminés par le contrat présenté. Ils doivent être définis par les conventions du template, des extensions ou la configuration applicative.

## 9. Comparaison OpenAPI et AsyncAPI

| Responsabilité | OpenAPI | AsyncAPI |
|---|---|---|
| Contrat | openapi.yaml | asyncapi.yaml |
| DTO | Générables | Générables |
| Communication | HTTP | Kafka |
| Opérations | GET, POST, PUT… | Publish, Consume |
| Bibliothèque Rust | Reqwest | Rdkafka |
| Logique métier | Manuelle | Manuelle |

## 10. Limites et validation

Aucun template officiel Rust/Kafka complet n'a été identifié dans la liste officielle consultée. Le code est une illustration du résultat attendu, non une génération effectivement réalisée. Il n'a pas été compilé ni testé. Le YAML doit également être validé avant intégration.

Pour un prototype : créer le template, valider le contrat, générer les deux applications, compiler, démarrer Kafka, tester les échanges et les offsets, puis intégrer la génération en CI/CD. Pour la production, ajouter sécurité, observabilité, compatibilité des versions, gestion des erreurs et tests de reprise.

## 11. Conclusion

AsyncAPI peut devenir la source de génération de la couche de communication Kafka, au-delà de la documentation et des DTO. Le développeur se concentre sur la logique métier, tandis que les mécanismes répétitifs sont centralisés dans un générateur réutilisable.

## Références

- https://www.asyncapi.com/docs/tools/generator
- https://www.asyncapi.com/docs/tools/generator/template
- https://www.asyncapi.com/docs/tools/generator/template-development
- https://www.asyncapi.com/docs/tools/generator/usage
