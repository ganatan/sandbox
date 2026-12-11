# 040 — Contract First : conception OpenAPI et AsyncAPI avec Apicurio

## 1. Objectif

Définir les contrats de communication avant de développer les applications. Dans cette architecture, Apicurio Registry constitue la source de vérité des contrats publiés et approuvés.

Aucune application métier n'est nécessaire pour créer un premier contrat.

## 2. Qui définit les contrats ?

Les architectes et les développeurs des services producteurs et consommateurs définissent ensemble les données, les opérations, les endpoints HTTP, les topics Kafka et les règles de compatibilité.

La conception est une activité humaine. Les outils assistent la rédaction et la validation ; ils ne déterminent pas seuls les besoins métier.

## 3. Outils de conception

| Outil | OpenAPI | AsyncAPI |
|---|---|---|
| Apicurio Designer | Oui, selon version et configuration | Oui, selon version et configuration |
| Swagger Editor | Oui | Non |
| AsyncAPI Studio | Non | Oui |
| VS Code avec extensions | Oui | Oui |
| Éditeur YAML ou JSON | Oui | Oui |

Apicurio Designer, issu d'Apicurio Studio, est intégré à Apicurio Registry à partir de la branche 3.1. La disponibilité, l'activation et les fonctionnalités exactes doivent être vérifiées sur la version déployée.

Il est également possible de rédiger les contrats dans Git, de les valider en CI/CD et de les publier dans Apicurio via son API REST.

## 4. Exemple OpenAPI avant toute application

```yaml
openapi: 3.1.0
info:
  title: Countries API
  version: 1.0.0
paths:
  /countries/{id}:
    get:
      operationId: getCountry
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
            format: int32
      responses:
        '200':
          description: Country
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Country'
components:
  schemas:
    Country:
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

Le contrat définit le DTO et l'interaction HTTP. Il peut être publié avant l'existence du serveur ou du client.

## 5. Exemple AsyncAPI avant toute application

```yaml
asyncapi: 3.0.0
info:
  title: Countries Producer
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

Ce document décrit le producteur. Le consommateur peut disposer de son propre document avec une opération receive référençant le même canal et le même message. Les schémas communs peuvent être externalisés pour éviter leur duplication.

## 6. Architecture

```text
Architectes et développeurs
            |
Conception OpenAPI / AsyncAPI
            |
Validation et approbation
            |
Apicurio Registry
            |
Récupération des versions approuvées en CI/CD
            |
Génération DTO et couche de communication
            |
Applications Rust
            |
Logique métier
```

Apicurio stocke et distribue les contrats. Les générateurs produisent le code. Les développeurs implémentent la logique métier.

## 7. Organisation du registre

| Identifiant | Type | Version |
|---|---|---|
| countries-api | OpenAPI | 1.0.0 |
| cities-api | OpenAPI | 1.0.0 |
| countries-events | AsyncAPI | 1.0.0 |
| cities-events | AsyncAPI | 1.0.0 |
| country-schema | Avro | 1.0.0 |
| city-schema | Avro | 1.0.0 |

Les schémas Avro illustrent une autre possibilité de sérialisation ; ils ne sont pas nécessaires aux exemples JSON précédents.

## 8. Code First contre Contract First

| | Code First | Contract First |
|---|---|---|
| Point de départ | Code applicatif | Contrat |
| Source de vérité | Code | Contrat approuvé |
| Génération | Code vers contrat | Contrat vers code |
| REST Rust | Utoipa | Progenitor, générateur serveur adapté |
| Kafka Rust | Schemars pour JSON Schema | Typify, générateur AsyncAPI adapté |

Code First et Contract First peuvent coexister pendant une migration. Il faut cependant définir une source de vérité unique pour chaque contrat et éviter les modifications concurrentes non synchronisées.

## 9. Gouvernance et CI/CD

1. Concevoir le contrat.
2. Valider sa syntaxe et ses références.
3. Vérifier la compatibilité avec les versions existantes.
4. Faire approuver la modification.
5. Publier une version identifiée dans Apicurio.
6. Récupérer cette version précise dans les pipelines applicatifs.
7. Générer les DTO et les mécanismes de communication disponibles.
8. Compiler, tester et déployer les applications.

Ne pas dépendre systématiquement de la dernière version du contrat. Utiliser une version précise pour garantir la reproductibilité des builds.

Deux organisations sont possibles : conception directement dans Apicurio, ou conception dans Git avec publication automatisée. Dans le second cas, Git est la source de conception et Apicurio la référence des versions publiées. Les contrôles d'approbation et de compatibilité doivent être explicitement configurés ; le stockage d'un format ne garantit pas tous ces contrôles.

## 10. Limites

Apicurio ne génère pas à lui seul les applications Rust. Progenitor peut générer un client HTTP ; la génération serveur nécessite un outil adapté. Pour Kafka, la génération complète peut nécessiter un template AsyncAPI personnalisé.

Les exemples sont illustratifs et n'ont pas été validés par un parseur ni exécutés. La version d'Apicurio, les capacités du Designer, les règles de compatibilité et les générateurs Rust restent à qualifier par un prototype.

## 11. Conclusion

Le contrat peut exister avant toute application. L'entreprise définit ses communications, publie les contrats approuvés et développe ensuite les applications qui les respectent.

Cette architecture est une option à étudier dans l'ADR, et non une décision déjà validée.

**Les contrats définissent comment les applications doivent communiquer.**

## Références

- https://www.apicur.io/registry/
- https://spec.openapis.org/oas/v3.1.0
- https://www.asyncapi.com/docs/reference/specification/v3.0.0

## Documents complémentaires

- [037 — Versionnement et Schema Registry](037-rest-kafka-contrats-versionnement-schema-registry.md)
- [038 — Génération Rust Kafka avec AsyncAPI](038-asyncapi-generation-code-rust-kafka.md)
- [039 — Démarche ADR Kafka](039-adr-kafka-serialization-demonstration-rest-contrats.md)
