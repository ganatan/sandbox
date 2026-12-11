# 037 — REST, Kafka, sérialisation et gouvernance des contrats

## 1. Les quatre couches fondamentales

| Couche | Responsabilité | Technologies |
|---|---|---|
| Communication | Transporter les données | HTTP, Kafka |
| Sérialisation | Transformer les données en octets | JSON, Avro, Protobuf, Thrift |
| Schéma | Définir la structure des données | JSON Schema, Avro Schema, Protobuf, Thrift IDL |
| Contrat complet | Décrire les données et les interactions | OpenAPI, AsyncAPI |

HTTP et Kafka sont indépendants du format de sérialisation. REST est un style architectural, HTTP un protocole et Kafka une plateforme de messagerie.

## 2. Sérialisation et désérialisation

DTO Rust → sérialisation → Vec<u8> → HTTP ou Kafka → désérialisation → DTO Rust.

La sérialisation transforme une structure en octets. La désérialisation réalise l'opération inverse.

## 3. JSON contre Avro

JSON :

```json
{"id":1,"name":"France"}
```

Avro binaire brut (hexadécimal) :

```text
02 0C 46 72 61 6E 63 65
```

| Caractéristique | JSON | Avro brut |
|---|---|---|
| Taille de cet exemple | 24 octets | 8 octets |
| Lisibilité humaine | Oui | Non |
| Schéma explicite obligatoire | Non | Oui |
| Noms des propriétés transportés | Oui | Non |
| Décodage sans schéma métier | Oui | Non |

JSON transporte les noms des propriétés et leurs valeurs, mais pas le schéma métier complet. Avro sépare la description des données de leur encodage. Le consommateur doit connaître le schéma d'écriture. La comparaison de taille exclut les métadonnées et le framing ; elle ne constitue pas un benchmark.

## 4. Les formats de sérialisation

| Format | Schéma | Bibliothèque Rust |
|---|---|---|
| JSON | JSON Schema (.json) | serde_json |
| Avro | Avro Schema (.avsc) | apache-avro |
| Protobuf | .proto | prost |
| Thrift | .thrift | thrift |

JSON Schema est facultatif pour sérialiser du JSON. Avro, Protobuf et Thrift s'appuient sur une définition de structure pour leur fonctionnement typé. Aucun format n'est universellement supérieur.

## 5. DTO et schéma

```rust
struct CountryDto {
    id: i32,
    name: String,
}
```

```json
{
  "type": "object",
  "properties": {
    "id": {"type": "integer"},
    "name": {"type": "string"}
  },
  "required": ["id", "name"]
}
```

Le DTO représente les données dans le code. Le schéma formalise leur structure indépendamment du langage. Le schéma JSON illustratif ne reproduit pas toutes les contraintes de i32 ; des bornes minimum et maximum seraient nécessaires pour cela.

## 6. OpenAPI et AsyncAPI

OpenAPI trouve son origine dans Swagger, créé en 2010 par Tony Tam. AsyncAPI est créé en 2016 par Fran Méndez pour les architectures événementielles.

| | OpenAPI | AsyncAPI |
|---|---|---|
| Données | JSON Schema (OpenAPI 3.1) | JSON Schema, Avro, Protobuf… |
| Interactions | Endpoints, méthodes HTTP, paramètres, réponses, sécurité | Canaux, topics, publication, consommation, protocoles, sécurité |

**Contrat complet = contrat des données + contrat des interactions.**

Les deux spécifications peuvent être représentées en YAML ou JSON. Le format du document est indépendant de la sérialisation des messages. Les deux sont facultatives.

## 7. Niveaux de formalisation

| Niveau | REST | Kafka |
|---|---|---|
| Contrat implicite | DTO Rust | DTO Rust avec JSON |
| Contrat des données | JSON Schema | JSON Schema, Avro… |
| Contrat complet | OpenAPI | AsyncAPI |

Sans OpenAPI ou AsyncAPI, les informations de communication sont définies dans le code, la configuration ou la documentation. Avec ces spécifications, elles sont formalisées dans un document standardisé.

## 8. Git et Schema Registry

| Responsabilité | Git | Schema Registry |
|---|---|---|
| Stockage | Oui | Oui |
| Versionnement | Oui | Oui |
| Distribution | Git / CI/CD | API REST |
| Compatibilité | Outils supplémentaires | Contrôles selon le format et la configuration |
| Récupération dynamique | À intégrer | API spécialisée |
| Infrastructure spécialisée | Non | Oui |

Un Schema Registry est une application serveur spécialisée dans la gestion des schémas et éventuellement des contrats complets. Il n'est obligatoire ni pour REST, ni pour Kafka, ni pour Avro.

## 9. Versionnement REST sans Registry

```text
api-contracts/
├── v1/
│   └── openapi.json
└── v2/
    └── openapi.json
```

```text
GET /api/v1/countries/1
GET /api/v2/countries/1
```

Les consommateurs utilisent les contrats correspondants. Les clients peuvent être générés à la compilation. La CI/CD contrôle les ruptures de compatibilité. Le serveur doit réellement implémenter les versions annoncées.

## 10. Versionnement Kafka sans Registry

```text
kafka-contracts/
├── v1/
│   └── country.avsc
└── v2/
    └── country.avsc
```

Le producteur identifie le schéma, par exemple avec un header Kafka :

```text
schema-version: 2
```

Le consommateur sélectionne le schéma d'écriture correspondant parmi ceux dont il dispose. Un topic peut contenir simultanément des messages V1 et V2. Les anciens messages peuvent être relus longtemps après leur production. Il faut donc conserver les schémas nécessaires et gérer la compatibilité des lecteurs.

## 11. Kafka avec Schema Registry

```text
[Schema ID 42] + [Données binaires Avro]
```

Cette représentation est conceptuelle : le framing exact dépend du produit et de la bibliothèque.

Le consommateur identifie le schéma d'écriture, le récupère auprès du Registry si nécessaire et le conserve généralement en cache. L'identifiant est une référence, pas un pointeur mémoire.

Sans Registry, la distribution et la sélection des schémas sont à gérer dans les applications ou la CI/CD. Avec Registry, une partie de la complexité est transférée vers une infrastructure spécialisée et ses bibliothèques clientes.

## 12. REST et Kafka avec Registry

| | REST + JSON | Kafka + Avro |
|---|---|---|
| Gestion des contrats | Oui | Oui |
| Versionnement | Oui | Oui |
| Contrôle de compatibilité | Possible | Possible |
| Récupération à la compilation | Possible | Possible |
| Récupération à l'exécution | Facultative | Utile pour le décodage dynamique |

La différence de décodage provient du format de sérialisation. JSON peut être décodé sans schéma métier préalable. Avro nécessite son schéma d'écriture. REST avec Avro rencontrerait la même problématique. Kafka ajoute la conservation et la relecture des messages historiques.

## 13. Outils Rust et CI/CD

| Outil | Responsabilité |
|---|---|
| Serde | Sérialisation et désérialisation |
| serde_json | Sérialisation JSON |
| Schemars | Génération de JSON Schema |
| Typify | Génération de DTO depuis JSON Schema |
| Utoipa | Génération d'OpenAPI |
| Progenitor | Génération de DTO et client HTTP |
| OpenAPI Generator | Génération de code multilangage |
| apache-avro | Sérialisation Avro |
| Prost | Sérialisation Protobuf |
| Reqwest | Client HTTP |
| Rdkafka | Client Kafka |
| Pact | Tests des contrats d'interaction |
| oasdiff | Détection des incompatibilités OpenAPI |

## 14. Comparaison des registres

| Solution | JSON Schema | Avro | Protobuf | OpenAPI | AsyncAPI |
|---|---|---|---|---|---|
| Apicurio | Oui | Oui | Oui | Oui | Oui |
| Confluent | Oui | Oui | Oui | Non natif | Non natif |
| Karapace | Oui | Oui | Oui | Non natif | Non natif |
| Redpanda | Oui | Oui | Oui | Non natif | Non natif |
| AWS Glue | Oui | Oui | Oui | Non natif | Non natif |

Confluent est spécialisé dans les schémas de sérialisation. Apicurio propose une gestion plus générale des contrats. EventCatalog peut compléter ces outils pour la documentation et la découverte, mais ne remplace pas directement un registre de sérialisation à l'exécution.

Les capacités exactes, les licences, la prise en charge de Thrift et les règles de compatibilité doivent être vérifiées selon les versions retenues. Ce tableau est une présélection architecturale, non une qualification exhaustive.

## 15. Architecture centralisée possible

```text
Git
  |
CI/CD (validation, compatibilité, publication)
  |
Apicurio Registry
  |-- OpenAPI
  |-- AsyncAPI
  |-- JSON Schema
  |-- Avro Schema
  |-- Protobuf
  |
  +-- Services Rust REST / HTTP
  +-- Services Rust Kafka
```

Git conserve les sources. La CI/CD valide et publie. Le Registry distribue les contrats et schémas. La prise en charge d'un document ne garantit pas la disponibilité de tous les contrôles de compatibilité.

## 16. Contrôles de compatibilité

| Moment | Contrôle |
|---|---|
| Conception | Définition du contrat |
| Compilation | Vérification des types générés |
| CI/CD | Compatibilité des versions et tests d'interaction |
| Exécution | Désérialisation, validation éventuelle, gestion des erreurs |

La compilation ne garantit pas la compatibilité des applications déjà déployées. Aucun outil ne garantit seul la totalité des contrôles.

## 17. Décisions architecturales

| Décision | Choix |
|---|---|
| Communication | HTTP, Kafka |
| Sérialisation | JSON, Avro, Protobuf, Thrift |
| Formalisation | Schéma seul ou contrat complet |
| Gestion | Git, Registry ou les deux |
| Compatibilité | Compilation, CI/CD, exécution |

## 18. Conclusion

Pour une architecture simple, Git et des contrôles en CI/CD peuvent suffire. Pour de nombreux microservices évoluant indépendamment, un registre centralisé comme Apicurio mérite d'être étudié.

OpenAPI et AsyncAPI formalisent les communications. Les schémas formalisent les données. Le Registry permet de gérer leur évolution.

Le choix du format doit être justifié par l'analyse de l'existant, les besoins réels et éventuellement un benchmark. Les intégrations Rust et les capacités exactes des registres restent à valider par un prototype.

**L'objectif est de garantir le maximum de fiabilité avec le minimum de complexité.**
