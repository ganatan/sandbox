# 046 — Apicurio et génération des DTO, routes, contrôleurs, producteurs et consommateurs Rust

16 décembre 2026 · Proposition à valider par un prototype · Suite du [document 045](045-rust-contract-first-openapi-asyncapi-generation.md)

## 1. Que veut-on automatiser ?

Un client Angular crée un film par `POST /movies`. Le service Movie enregistre le film, répond avec son identifiant et publie l’événement `MovieCreated`. Le service Statistics consomme cet événement pour mettre à jour ses compteurs.

**Objectif proposé** — Générer les structures et les mécanismes de communication répétitifs. L’équipe écrit les règles métier, la persistance et les choix de fiabilité qui dépendent du service.

```mermaid
flowchart TD
    R[(Apicurio Registry)] -->|OpenAPI| H[Génération Axum]
    R -->|AsyncAPI| K[Templates Kafka]
    R -->|Protobuf| P[prost-build]
    H -->|Routes et DTO JSON| M[Movie]
    K -->|Producteur| M
    K -->|Consommateur| S[Statistics]
    P -->|MovieCreated| M
    P -->|MovieCreated| S
    A[Angular] -->|POST /movies| M
    M -->|movie.created| B[(Kafka)]
    B --> S
```

Les trois générateurs interviennent au build. Les échanges HTTP et Kafka ont lieu à l’exécution.

## 2. Du DTO au contrat

Le DTO (*Data Transfer Object*) a d’abord servi à regrouper des données pour réduire les appels distants. Il permet aussi de choisir les champs échangés indépendamment des tables et des objets métier.

| Élément | Rôle | Exemple |
|---|---|---|
| DTO | Représentation dans le langage de l’application | Structure Rust `MovieInput` |
| Schéma | Champs, types et contraintes | Message Protobuf `MovieCreated` |
| Contrat | Opérations, routes ou canaux, messages et réponses | OpenAPI ou AsyncAPI |
| Registry | Stockage, versions et règles de compatibilité disponibles | Apicurio Registry |
| Sérialisation | Conversion des données en octets | serde_json ou prost |

Un registre commun peut héberger plusieurs contrats par domaine. Un contrat peut décrire plusieurs formats. La prise en charge effective de chaque format dépend du générateur choisi.

## 3. Quels artefacts publier dans Apicurio ?

Exemple dans le groupe `boxymovies`, version initiale `1.0.0`.

| Identifiant | Type | Contenu |
|---|---|---|
| movie-rest | OPENAPI | POST /movies, MovieInput, MovieOutput et réponse 201 |
| movie-events | ASYNCAPI | Opération send du service Movie sur movie.created |
| statistics-events | ASYNCAPI | Opération receive du service Statistics sur le même canal |
| movie-created | PROTOBUF | Définition partagée de MovieCreated |

Les schémas JSON restent dans OpenAPI tant qu’ils sont propres à cette API. On peut les extraire et les référencer lorsqu’ils sont réutilisés. Pour Kafka, les deux contrats décrivent chacun le point de vue de leur application.

### Exemple REST

| Étape | Données |
|---|---|
| Requête MovieInput | `{"name":"Dune","year":2021}` |
| Réponse 201 MovieOutput | `{"id":1001,"name":"Dune","year":2021}` |
| Événement MovieCreated | Le producteur encode les trois champs en Protobuf avec la clé Kafka `1001` |

L’événement et la réponse peuvent évoluer séparément. Les champs internes de la base restent privés.

### Exemple Kafka

Schéma source de l’événement, conservé dans l’artefact `movie-created`.

```proto
syntax = "proto3";

package movie;

message MovieCreated {
  int64 id = 1;
  string name = 2;
  int32 year = 3;
}
```

Extrait du message AsyncAPI 3 obtenu après assemblage par la CI.

```yaml
components:
  messages:
    MovieCreated:
      contentType: application/protobuf
      payload:
        schemaFormat: application/vnd.google.protobuf;version=3
        schema: |
          syntax = "proto3";
          package movie;
          message MovieCreated {
            int64 id = 1;
            string name = 2;
            int32 year = 3;
          }
```

La CI injecte le texte du fichier source dans le YAML et vérifie le résultat. Cette méthode évite de maintenir deux copies manuelles. AsyncAPI 3 exige une chaîne pour un schéma Protobuf intégré. Un simple `$ref` vers un fichier `.proto` brut ne garantit pas la résolution par les outils. OpenAPI peut décrire un corps binaire HTTP sans en déduire automatiquement les types Protobuf.

## 4. Jusqu’où générer le code Rust ?

| Cible | Outil proposé | Travail restant |
|---|---|---|
| DTO JSON | OpenAPI Generator ou Typify sur JSON Schema | Vérifier types, champs facultatifs et contraintes |
| Routes Axum | OpenAPI Generator, générateur rust-axum en bêta | Tester le routage, les extracteurs et les réponses |
| Contrôleurs | Interfaces générées et adaptateurs personnalisés si nécessaire | Relier au service et traduire les erreurs métier |
| DTO Protobuf | prost-build avec protoc | Mapper le domaine vers le message et inversement |
| Producteur | AsyncAPI Generator avec template Rust et rdkafka | Définir clé, confirmation de livraison et reprises |
| Consommateur | AsyncAPI Generator avec template Rust et rdkafka | Définir groupe, offsets, traitement des échecs et doublons |
| Service et repository | Code applicatif | Règles métier, transactions et persistance |

Exemple de signatures cibles pour les adaptateurs, à valider par le prototype.

```rust
pub trait MoviePublisher {
    async fn publish_movie_created(&self, event: MovieCreated) -> Result<(), PublishError>;
}

pub trait MovieHandler {
    async fn on_movie_created(&self, event: MovieCreated) -> Result<(), ProcessingError>;
}
```

Le template produit l’implémentation technique de la publication et la boucle de consommation. Statistics implémente le traitement métier de `on_movie_created`. Une régénération doit pouvoir remplacer entièrement le répertoire généré sans écraser cette implémentation.

## 5. Build et exécution

Exemple Bash pour récupérer une version publiée avec l’API v3 d’un registre local sans authentification.

```bash
set -eu
base=http://localhost:8080/apis/registry/v3/groups/boxymovies/artifacts
mkdir -p contracts
curl -fsS "$base/movie-rest/versions/1.0.0/content" -o contracts/openapi.yaml
curl -fsS "$base/movie-events/versions/1.0.0/content" -o contracts/movie-asyncapi.yaml
curl -fsS "$base/statistics-events/versions/1.0.0/content" -o contracts/statistics-asyncapi.yaml
curl -fsS "$base/movie-created/versions/1.0.0/content" -o contracts/movie-created.proto
```

1. Épingler les versions des artefacts, des générateurs et des templates. Vérifier leurs empreintes.
2. Valider les contrats et contrôler les changements avec les règles disponibles pour chaque format.
3. Générer les modules Rust à partir des fichiers locaux, puis compiler et tester les deux applications.
4. Tester les échanges entre anciennes et nouvelles versions avant de déployer.

**Option initiale** — Utiliser Apicurio au build et échanger du Protobuf brut sur un topic dont le type est connu. Les applications déployées peuvent fonctionner lorsque le registre est indisponible.

**Option à évaluer** — Associer un identifiant de schéma au message selon une convention commune et consulter le registre avec un cache. Cette intégration demande un encodage partagé et une gestion des indisponibilités. La combinaison prost et rdkafka seule ne fournit pas ce mécanisme.

## 6. Que détecte-t-on réellement ?

| Modification ou incident | Détection attendue |
|---|---|
| Renommer name en title dans Protobuf en conservant le numéro 2 et le type string | Le code Rust régénéré qui accède encore à name échoue à la compilation. Le binaire reste compatible pour ce changement |
| Renommer un champ JSON obligatoire sans alias | Un ancien client peut échouer à la désérialisation malgré deux builds réussis |
| Recevoir deux fois le même événement | Le consommateur doit garantir l’idempotence, par exemple avec une clé unique par film créé |
| Arrêt après insertion SQL et avant publication Kafka | Si la livraison est indispensable, enregistrer l’événement dans une outbox dans la même transaction que le film |

## 7. Proposition pour l’ADR

Commencer avec un seul parcours complet, de la requête Angular au compteur Statistics. Valider la génération Axum puis développer les templates Kafka sur ce cas. Généraliser après avoir mesuré le coût de maintenance des templates et les interventions manuelles nécessaires à chaque évolution.

Le prototype est concluant si une régénération propre compile, si le client reçoit une réponse 201, si Statistics compte le film une seule fois après rejeu et si la CI signale une modification incompatible avant déploiement.

## Références

- [Martin Fowler — Data Transfer Object](https://martinfowler.com/eaaCatalog/dataTransferObject.html)
- [Apicurio Registry — Gestion des artefacts par API REST](https://www.apicur.io/registry/docs/apicurio-registry/3.5.x/getting-started/assembly-managing-registry-artifacts-api.html)
- [OpenAPI 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)
- [AsyncAPI 3.0 — Multi Format Schema Object](https://www.asyncapi.com/docs/reference/specification/v3.0.0#multiFormatSchemaObject)
- [OpenAPI Generator — rust-axum](https://openapi-generator.tech/docs/generators/rust-axum/)
- [AsyncAPI Generator](https://www.asyncapi.com/docs/tools/generator)
- [prost-build](https://docs.rs/prost-build/)
