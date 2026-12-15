# 045 — Contract-first Rust : OpenAPI, AsyncAPI et génération de code

Date : 2026-12-15  
Statut : proposition à qualifier

## 1. Contexte et problème

Des applications REST et Kafka doivent partager des interfaces stables, versionnées et indépendantes des langages. Écrire séparément les DTO et les mécanismes de communication expose à des divergences. L'objectif est de distinguer la standardisation des données de celle des échanges, puis de déterminer jusqu'où automatiser le code Rust.

L'étude de l'existant doit inventorier les contrats, langages, versions, topics, consommateurs, contraintes de sécurité, exigences de qualification et pratiques CI/CD. Aucune exigence interne particulière n'est présumée dans cette proposition.

## 2. Définitions

- Schéma : structure et types des données.
- Contrat : schémas, opérations et modalités de communication.
- Registry : service de stockage, distribution et versionnement des artefacts contractuels ; les règles de compatibilité dépendent du produit et de sa configuration.
- Contract-first : le contrat est défini avant l'implémentation et pilote la génération.

## 3. Comparatif des outils

| Fonction | Typify | OpenAPI Generator rust-axum | Prost-build | AsyncAPI Generator + template Rust |
|---|---|---|---|---|
| Entrée | JSON Schema | OpenAPI | .proto | AsyncAPI + .proto |
| DTO | Oui | Oui | Oui | Via Prost |
| Sérialisation | Serde | Serde | Prost | Via Prost |
| Routes HTTP | Non | Oui | Non | Sans objet |
| Interfaces contrôleur | Non | Oui | Non | Sans objet |
| Producer Kafka | Non | Non | Non | Générable |
| Consumer Kafka | Non | Non | Non | Générable |
| Handler Kafka | Non | Non | Non | Générable |
| Métier et persistance | Manuel | Manuel | Manuel | Manuel |

Typify génère des types Rust depuis JSON Schema, pas les routes. OpenAPI Generator exploite également les opérations HTTP. Prost-build génère les types et implémentations Protobuf, pas les mécanismes Kafka. AsyncAPI décrit les opérations événementielles, mais leur génération Rust nécessite un template adapté et qualifié.

## 4. REST JSON : code manuel

```rust
use axum::{routing::get, Json, Router};
use serde::Serialize;

#[derive(Serialize)]
struct Movie {
    id: i32,
    name: String,
}

async fn get_movies() -> Json<Vec<Movie>> {
    Json(vec![Movie { id: 1, name: "Dune".into() }])
}

#[tokio::main]
async fn main() {
    let app = Router::new().route("/movies", get(get_movies));
    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

Dépendances : axum, tokio (macros et runtime multithread), serde (derive). Axum assure le transport HTTP et utilise la sérialisation JSON.

## 5. REST JSON : contrat OpenAPI

```yaml
openapi: 3.0.3
info:
  title: Movies API
  version: 1.0.0
paths:
  /movies:
    get:
      operationId: getMovies
      responses:
        '200':
          description: Liste des films
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Movie'
components:
  schemas:
    Movie:
      type: object
      required: [id, name]
      properties:
        id:
          type: integer
          format: int32
        name:
          type: string
```

```bash
openapi-generator-cli generate -i openapi.yaml -g rust-axum -o generated
```

Le générateur produit les modèles, le routage et les interfaces serveur. Le code métier implémente les interfaces générées. Axum reste le framework HTTP. Exemple de forme cible, non compilable tel quel sans adaptation aux signatures réellement générées :

```rust
use axum::{Router, serve};
use generated::{models::Movie, apis::MoviesApi, server::create_router};

#[derive(Clone)]
struct Application;

impl MoviesApi for Application {
    async fn get_movies(&self) -> Vec<Movie> {
        vec![Movie { id: 1, name: "Dune".into() }]
    }
}

#[tokio::main]
async fn main() {
    let app: Router = create_router(Application);
    let listener = tokio::net::TcpListener::bind("127.0.0.1:3000").await.unwrap();
    serve(listener, app).await.unwrap();
}
```

Les imports, traits, réponses typées et paramètres doivent être adaptés à la version retenue. Un client Rust peut être généré séparément avec le générateur rust.

## 6. Kafka Protobuf : contrat AsyncAPI

```yaml
asyncapi: 3.0.0
info:
  title: Movies Events
  version: 1.0.0
servers:
  kafka:
    host: localhost:9092
    protocol: kafka
channels:
  moviesCreated:
    address: movies.created
    messages:
      MovieCreated:
        $ref: '#/components/messages/MovieCreated'
operations:
  publishMovie:
    action: send
    channel:
      $ref: '#/channels/moviesCreated'
components:
  messages:
    MovieCreated:
      contentType: application/protobuf
      payload:
        schemaFormat: application/vnd.google.protobuf;version=3
        schema:
          $ref: './schemas/movie.proto'
```

Ce contrat décrit le point de vue du producteur. Le contrat du consommateur déclare une opération receive sur le même canal. Le support du référencement externe Protobuf doit être vérifié avec le parseur retenu.

```protobuf
syntax = "proto3";
package movies;
message Movie {
  int32 id = 1;
  string name = 2;
}
```

build.rs :

```rust
fn main() {
    println!("cargo:rerun-if-changed=schemas/movie.proto");
    prost_build::compile_protos(&["schemas/movie.proto"], &["schemas"]).unwrap();
}
```

Le projet utilise prost en dépendance et prost-build en build-dependency, ainsi que protoc. Le transport repose sur rdkafka.

## 7. Template Rust Kafka

Un template interne peut parcourir les opérations AsyncAPI, résoudre les références de messages et générer des méthodes typées. Pour chaque opération send, produire une méthode de publication ; pour receive, produire une interface de handler et un mécanisme de réception.

Exemple de fragment Nunjucks conceptuel, alimenté par un modèle normalisé préparé à partir du contrat :

```nunjucks
{% for op in sendOperations %}
pub async fn {{ op.rustName }}(
    &self,
    key: &str,
    message: {{ op.rustType }},
) -> Result<(), KafkaError> {
    let payload = message.encode_to_vec();
    self.producer
        .send(
            FutureRecord::to("{{ op.topic }}")
                .key(key)
                .payload(&payload),
            Duration::from_secs(5),
        )
        .await
        .map(|_| ())
        .map_err(|(error, _)| error)
}
{% endfor %}
```

Le modèle normalisé n'est pas fourni automatiquement par AsyncAPI Generator : un adaptateur doit le construire, valider les identifiants Rust et résoudre les types Protobuf. Les imports prost::Message, rdkafka::producer::FutureRecord, rdkafka::error::KafkaError et std::time::Duration sont générés dans le module contenant le producer.

Commande cible après développement du template :

```bash
asyncapi generate fromTemplate asyncapi.yaml ./templates/rust-kafka -o ./src/generated
```

Exemple d'appel métier cible :

```rust
let movie = Movie { id: 1, name: "Dune".into() };
producer.publish_movie("1", movie).await?;
```

Le consumer doit gérer la désérialisation, les offsets, les erreurs, les retries, la stratégie de livraison et les messages invalides. Ces choix ne découlent pas tous automatiquement du contrat. Le template présenté est une esquisse, non un package opérationnel testé.

## 8. Évolution des contrats

Ajouter year comme champ obligatoire dans OpenAPI, ou comme champ int32 numéro 3 dans Protobuf, puis régénérer les DTO. Une initialisation Rust explicite qui omet year provoquera normalement E0063. Le développeur corrige le métier :

```rust
Movie { id: 1, name: "Dune".into(), year: 2021 }
```

En Protobuf 3, un ancien message sans year reste décodable avec la valeur 0 pour un scalaire non optional. La compilation locale ne garantit donc pas la compatibilité des applications déployées. Des constructions utilisant Default peuvent également éviter cette erreur de compilation. Il faut vérifier la compatibilité des versions, tester les échanges et valider les contraintes métier à l'exécution.

Ne jamais réécrire les fichiers générés à la main. Séparer generated/ des contrôleurs, services et repositories manuels.

## 9. Options considérées

| Option | Avantage | Limite |
|---|---|---|
| Code manuel | Faible coût initial | Divergence et répétition |
| Schémas partagés | DTO cohérents | Transport non formalisé |
| OpenAPI et AsyncAPI | Interfaces complètes et indépendantes des langages | Outillage à qualifier |
| Contrats et registry | Gouvernance et distribution centralisées | Exploitation et intégration supplémentaires |

## 10. Décision proposée

Adopter OpenAPI pour REST et AsyncAPI pour Kafka. Générer les DTO systématiquement lorsque possible. Qualifier la génération des mécanismes HTTP et expérimenter un template Kafka Rust avant généralisation. Privilégier Protobuf pour Kafka sous réserve des mesures réelles et des contraintes de compatibilité ; cette décision de sérialisation doit être traitée dans un ADR distinct.

Git interne peut constituer la première source de vérité. Un registry tel qu'Apicurio peut compléter la distribution et les contrôles selon les besoins. Le registry ne remplace ni les tests ni la validation métier. L'intégration d'un registry Protobuf peut nécessiter un framing spécifique, différent des octets Prost bruts.

## 11. CI/CD et qualification

1. Valider les contrats et leurs références.
2. Contrôler les changements incompatibles.
3. Générer avec des versions d'outils et de templates épinglées.
4. Exécuter cargo check, cargo test et les tests d'intégration.
5. Tester les échanges entre anciennes et nouvelles versions.
6. Contrôler les dépendances, la provenance et la reproductibilité hors ligne.
7. Mesurer les coûts de maintenance et les performances réelles.

## 12. Conséquences

Avantages : source de vérité partagée, traçabilité, réduction du code répétitif, indépendance des langages, détection anticipée de certaines erreurs.

Inconvénients : maintenance des contrats et templates, maturité variable des générateurs, formation, gestion des versions et nécessité de conserver les contrôles runtime.

Critère de succès : démontrer sur un POC REST et Kafka que la modification d'un contrat entraîne une régénération reproductible, que les incompatibilités structurelles sont détectées et que les échanges entre versions sont testés.

## 13. Références techniques

- https://spec.openapis.org/oas/v3.0.3
- https://www.asyncapi.com/docs/reference/specification/v3.0.0
- https://openapi-generator.tech/docs/generators/rust-axum/
- https://www.asyncapi.com/docs/tools/generator
- https://github.com/oxidecomputer/typify
- https://github.com/tokio-rs/prost
- https://github.com/fede1024/rust-rdkafka
- https://protobuf.dev/programming-guides/proto3/

Les exemples de génération sont pédagogiques et n'ont pas été exécutés ni compilés dans cette documentation. La proposition est générique et ne contient aucune donnée interne d'entreprise.
