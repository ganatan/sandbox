# 034 — Kafka, Schema Registry et contrats API : étude de l'existant

## 1. Objectif

Déterminer si un Schema Registry apporte une valeur réelle à une architecture Kafka existante. Ne pas présupposer sa nécessité. Le choix du format de sérialisation et celui de la gouvernance des contrats sont deux décisions distinctes.

## 2. Contrats REST et Kafka

| REST | Kafka |
|---|---|
| OpenAPI | Avro, Protobuf, JSON Schema |
| Requête et réponse HTTP | Événement publié et consommé |
| Contrat généralement connu au développement | Contrat connu au développement, schéma d'écriture éventuellement récupéré au runtime |
| Compatibilité vérifiable en CI/CD | Compatibilité vérifiable en CI/CD et lors de l'enregistrement dans un registre |

Deux services REST n'ont pas nécessairement besoin de versions identiques du contrat : elles doivent être compatibles. Il en va de même pour Kafka.

## 3. Sans Schema Registry

Les schémas sont versionnés dans Git, distribués aux applications et testés en CI/CD. Pour Avro, le consommateur doit pouvoir identifier et retrouver le schéma d'écriture exact, y compris pour les anciens messages.

```mermaid
flowchart LR
    A[Producer] --> K[Kafka]
    K --> B[Consumer]
```

Cette approche évite une dépendance réseau supplémentaire au runtime.

## 4. Avec Schema Registry

```mermaid
flowchart LR
    A[Producer] --> K[Kafka]
    K --> B[Consumer]
    A -. HTTP .-> R[Schema Registry]
    B -. HTTP .-> R
```

Le registre est un service indépendant qui stocke les schémas et leurs versions. Il ne transporte pas les messages.

- Développement : définition des contrats et intégration des bibliothèques.
- CI/CD ou déploiement : vérification de compatibilité et enregistrement des schémas.
- Runtime : récupération des identifiants et des schémas nécessaires, généralement avec cache.

Exemple avec l'encapsulation Avro classique de Confluent : un octet de format, quatre octets d'identifiant de schéma, puis les données binaires.

```mermaid
sequenceDiagram
    participant A as Producer
    participant R as Registry
    participant K as Kafka
    participant B as Consumer
    A->>R: Recherche du schéma
    R-->>A: ID 42
    A->>K: ID 42 + payload
    K-->>B: Message
    B->>R: Schéma 42 si absent du cache
    R-->>B: Schéma d'écriture
    Note over B: Désérialisation locale
```

## 5. Adaptation à l'exécution

Version 1 : id et name. Version 2 : id, name et country.

Avec Avro, un lecteur V1 peut ignorer le champ country ajouté par V2. Un lecteur V2 peut lire un message V1 si country possède une valeur par défaut appropriée dans le schéma de lecture.

Le registre fournit le schéma d'écriture ; la bibliothèque Avro réalise la résolution entre schémas. Le registre ne modifie pas le code métier et ne garantit pas la compatibilité sémantique.

Les politiques BACKWARD, FORWARD, FULL et leurs variantes transitives permettent de contrôler certaines évolutions lors de l'enregistrement. Elles ne constituent pas une validation automatique de chaque message Kafka.

## 6. Pourquoi Kafka présente un besoin particulier

Kafka conserve des messages selon sa politique de rétention. Un consommateur actuel peut devoir relire des événements produits avec plusieurs anciennes versions du contrat. Le registre facilite la récupération de ces schémas, à condition de les conserver aussi longtemps que nécessaire.

## 7. Étude de l'existant

| Domaine | Questions à documenter |
|---|---|
| Architecture | Quels services, producteurs, consommateurs, topics et équipes ? |
| Code | Quels formats, bibliothèques, sérialiseurs et désérialiseurs ? |
| Contrats | Où sont les schémas ? Comment sont-ils distribués et versionnés ? |
| Compatibilité | Quels tests et contrôles CI/CD existent ? |
| Déploiement | Les services évoluent-ils indépendamment ? |
| Rétention | Combien de temps les messages sont-ils conservés ? Sont-ils rejoués ? |
| Incidents | Quelles erreurs de décodage ou incompatibilités ont été observées ? |
| Infrastructure | Un registre existe-t-il déjà ? Quelles contraintes de disponibilité et de sécurité ? |

Pour chaque constat, conserver une preuve : fichier source, configuration, test, métrique ou incident documenté. Distinguer faits, hypothèses et informations inconnues.

## 8. Alternatives

| Alternative | Bénéfices | Contraintes |
|---|---|---|
| Maintien de l'existant | Aucun changement inutile | Limites existantes éventuelles |
| Git et CI/CD | Simplicité opérationnelle, contrôle avant déploiement | Distribution et identification des versions à organiser |
| Schema Registry | Centralisation, compatibilité, récupération dynamique | Service supplémentaire, disponibilité, sécurité, sauvegardes et migration |

Un registre indisponible peut empêcher un client sans schéma en cache de traiter certains messages. Les comportements exacts dépendent des bibliothèques et de leur configuration.

## 9. Intégration dans l'ADR

1. Contexte et étude de l'existant.
2. Problématique constatée.
3. Exigences de compatibilité et de rétention.
4. Alternatives et coûts.
5. Validation par tests de compatibilité, relecture et panne du registre si pertinent.
6. Décision motivée et conséquences.

## 10. Conclusion

Un Schema Registry est une option architecturale, pas une obligation Kafka. Si les contrats existants sont maîtrisés, le maintien de la solution peut être préférable. Si les versions coexistent, les équipes évoluent indépendamment et les anciens messages doivent être rejoués, le registre mérite une évaluation approfondie.

Ne pas chercher un problème que le Schema Registry pourrait résoudre : identifier les problèmes existants et déterminer si le registre constitue une réponse pertinente.

Ce document est une démarche d'étude, pas un audit réalisé ni une décision validée.

## Références

- https://kafka.apache.org/
- https://avro.apache.org/
- https://spec.openapis.org/
- https://docs.confluent.io/platform/current/schema-registry/index.html
