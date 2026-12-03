# Kafka et Rust — Du besoin de sérialisation à la décision architecturale

Date : 3 décembre 2026

## 1. Pourquoi Kafka ?

Imaginons plusieurs personnes qui communiquent directement. Une conversation synchrone exige généralement que les interlocuteurs soient disponibles simultanément. La coordination devient plus complexe lorsque les échanges se multiplient.

Une autre approche consiste à disposer d'un espace commun dans lequel chacun dépose ses messages et dans lequel les autres viennent les consulter à leur rythme.

Kafka applique cette logique sous la forme d'un journal distribué : les producteurs publient dans des topics, les consommateurs lisent les partitions et chaque groupe suit sa progression grâce aux offsets. La consommation ne supprime pas les messages ; leur conservation dépend de la politique de rétention ou de compaction. L'ordre est garanti au sein d'une partition, pas globalement entre partitions.

Kafka découple producteurs et consommateurs, permet la relecture et absorbe des volumes importants. Une consommation durablement inférieure à la production entraîne néanmoins une accumulation de retard.

## 2. Pourquoi la sérialisation ?

Kafka utilise un protocole réseau sur TCP. Les clés et valeurs des messages sont des octets dont Kafka ne connaît pas la structure métier.

Une application Rust manipule des structures typées. La sérialisation transforme ces structures en octets transmissibles ; la désérialisation reconstruit les données.

```text
Structure Rust
    ↓
Sérialisation
    ↓
Producer → Kafka → Consumer
                       ↓
                 Désérialisation
                       ↓
                 Structure Rust
```

La lisibilité humaine n'est pas le but premier de la sérialisation. C'est un avantage particulier des formats textuels.

### Exemple générique

```rust
struct Media {
    id: i64,
    name: String,
    year: i32,
    rating: f64,
    active: bool,
}
```

```json
{"id":1001,"name":"Example","year":2026,"rating":8.5,"active":true}
```

JSON est simple, interopérable, lisible et naturellement utilisable avec Serde. Mais les noms des propriétés et les représentations textuelles peuvent augmenter le volume des données. JSON est relativement léger pour un format textuel, pas nécessairement par rapport aux formats binaires.

## 3. Pourquoi comparer plusieurs formats ?

La facilité de lecture ne suffit pas à déterminer le meilleur format. Il faut également mesurer la taille, les temps d'encodage et de décodage, le débit, la latence, les ressources CPU et mémoire, le réseau et le stockage Kafka.

Il faut distinguer l'efficacité pour la machine de l'efficacité pour le développeur : simplicité de codage, lisibilité, diagnostic, compilation, dépendances, évolution des contrats et maintenance.

La référence est la solution JSON existante. Il ne s'agit pas de présupposer qu'elle doit être remplacée.

| Critère | JSON | Avro | Protobuf | Thrift |
|---|---|---|---|---|
| Encodage étudié | Texte | Binaire | Binaire | Compact binaire |
| Lisible directement | Oui | Non | Non | Non |
| Schéma requis pour l'approche étudiée | Non | Oui | Oui | Oui |
| Génération de code | Non nécessaire | Facultative | Généralement | Généralement |
| Bibliothèque Rust envisagée | serde_json | apache-avro | prost | thrift |
| Définition | Rust/JSON | .avsc | .proto | .thrift |

Un schéma Avro est nécessaire à l'encodage et au décodage ; il n'est pas nécessaire de le joindre intégralement à chaque message. La distribution des schémas et leur identification doivent être étudiées. Protobuf et Thrift nécessitent également un contrat connu des applications pour reconstruire les objets métier.

## 4. Architecture expérimentale

Un seul dépôt, un Cargo Workspace, une infrastructure Kafka et cinq applications Rust.

```text
kafka-serialization/
├── README.md
├── Cargo.toml
├── Cargo.lock
├── compose.yaml
├── docs/
│   ├── 001-kafka.md
│   ├── 002-serialization.md
│   ├── 003-benchmark.md
│   └── adr/
│       └── 001-kafka-serialization.md
├── applications/
│   ├── benchmark/
│   ├── json/
│   ├── avro/
│   ├── protobuf/
│   └── thrift/
├── schemas/
│   ├── message.avsc
│   ├── message.proto
│   └── message.thrift
├── datasets/
│   ├── small.json
│   ├── medium.json
│   └── large.json
└── results/
    ├── benchmark.json
    ├── benchmark.csv
    └── analysis.md
```

L'application benchmark implémente les quatre formats, utilise des données identiques et compare quantitativement leurs performances avec et sans Kafka.

Les quatre applications indépendantes implémentent chacune un producteur et un consommateur Kafka dans un seul format. Elles permettent de comparer qualitativement le développement et la maintenance sans masquer la complexité spécifique derrière une abstraction commune.

| Application | Objectif | Topic |
|---|---|---|
| benchmark | Comparaison quantitative des quatre formats | Les quatre topics |
| json | Expérience développeur JSON | serialization-json |
| avro | Expérience développeur Avro | serialization-avro |
| protobuf | Expérience développeur Protobuf | serialization-protobuf |
| thrift | Expérience développeur Thrift | serialization-thrift |

Les quatre topics ont des configurations équivalentes. Les tests de performance sont exécutés successivement afin de limiter les interférences.

## 5. Méthode de benchmark

### 5.1. Analyse de l'existant

Identifier les structures métier JSON, tailles et distributions des messages, débit normal et de pointe, configuration Kafka, compression, contraintes de latence, CPU, mémoire et besoins d'évolution. Utiliser des données synthétiques représentatives, sans données confidentielles.

### 5.2. Microbenchmark sans Kafka

Mesurer la taille des messages en octets, les temps de sérialisation et désérialisation en microsecondes, les opérations par seconde, le temps CPU et la mémoire. Distinguer les coûts d'initialisation des coûts récurrents. Préparer les données et les schémas hors de la boucle chronométrée.

### 5.3. Benchmark de bout en bout avec Kafka

Mesurer les débits de production et de consommation, la latence moyenne et les percentiles p95/p99, le trafic réseau, le stockage, le CPU du client et du broker, la mémoire et les erreurs. Tester avec et sans compression Kafka : la compression des lots peut réduire fortement les écarts entre JSON et les formats binaires.

Fixer le nombre de partitions, la réplication, les acknowledgments, le batching, les paramètres de compression et les paramètres consommateurs. Mesurer la latence avec un identifiant unique et une horloge commune ou synchronisée. Vérifier les messages reçus, les doublons et les pertes.

### 5.4. Scénarios

| Volume | Petit message | Moyen message | Gros message |
|---|---|---|---|
| 1 000 | Test | Test | Test |
| 10 000 | Test | Test | Test |
| 100 000 | Test | Test | Test |
| 1 000 000 | Test | Test | Test |

48 combinaisons format/taille/volume par mode de test, avant répétitions et variantes de compression.

Compiler en release, préchauffer, répéter les tests, alterner leur ordre, documenter le matériel, figer les dépendances et éviter les logs dans les boucles mesurées. Vérifier l'équivalence sémantique des données après décodage. Choisir des types et des plages de valeurs équivalents dans les quatre formats. Distinguer la taille du payload de la taille réellement transportée, y compris les éventuels identifiants de schéma.

### 5.5. Expérience développeur

Comparer l'installation, les dépendances, le nombre de lignes manuelles et générées séparément, la lisibilité, les outils de compilation, les erreurs, le diagnostic des messages, la documentation, la maturité Rust, la compatibilité ascendante et descendante, les contraintes d'exploitation et le coût de migration.

Tester concrètement l'ajout d'un champ facultatif et la lecture croisée entre deux versions de chaque contrat.

---

# ADR-001 — Évaluation des formats de sérialisation des messages Kafka en Rust

| Propriété | Valeur |
|---|---|
| Identifiant | ADR-001 |
| Date | 2026-12-03 |
| Statut | Proposed |
| Domaine | Architecture logicielle |
| Technologies | Rust, Apache Kafka |
| Solution actuelle | JSON |
| Alternatives | Avro, Protocol Buffers, Apache Thrift |

## 1. Contexte

Les applications Rust communiquent de manière asynchrone via Apache Kafka. Kafka transporte et stocke les clés et valeurs sous forme d'octets, indépendamment de leur représentation métier.

JSON est le format de référence. Il offre simplicité d'implémentation, lisibilité, interopérabilité, facilité de diagnostic et intégration avec Serde. L'augmentation potentielle du trafic justifie l'évaluation d'alternatives.

## 2. Problématique

JSON constitue-t-il la solution la plus adaptée aux besoins actuels et futurs ? Un autre format permettrait-il d'améliorer significativement les performances sans introduire de complexité excessive dans le développement, la maintenance ou l'exploitation ?

## 3. Objectifs

- Évaluer les performances de la solution actuelle.
- Identifier les alternatives pertinentes.
- Mesurer les gains potentiels et la consommation des ressources.
- Comparer la complexité des implémentations Rust.
- Évaluer la maintenabilité et l'évolution des structures.
- Identifier les contraintes de migration.
- Justifier une décision à partir de résultats reproductibles.

L'objectif n'est pas nécessairement de remplacer JSON.

## 4. Alternatives

### JSON

Solution de référence, format textuel. Bibliothèques serde et serde_json. Évolution des contrats à organiser au niveau applicatif.

### Apache Avro

Format binaire fondé sur un schéma. Bibliothèque apache-avro. Étudier la taille, les performances, la résolution des schémas writer/reader ainsi que leur distribution et leur versionnement. Un registre de schémas est une option, pas une obligation intrinsèque.

### Protocol Buffers

Format binaire structuré. Bibliothèques prost et prost-build. Étudier la compacité, les performances, les règles d'évolution des numéros de champs et la génération de code.

### Apache Thrift

Framework de définition et de sérialisation de structures. Bibliothèque thrift envisagée. Le protocole Compact est retenu pour les premiers tests. Les fonctionnalités RPC sont hors périmètre.

La disponibilité et les versions des bibliothèques et outils de génération devront être validées dans l'environnement cible.

## 5. Architecture expérimentale

Développer une infrastructure Kafka, une application commune de benchmark des quatre formats et quatre applications indépendantes, chacune disposant d'un producteur et d'un consommateur.

Les quatre topics utilisent des configurations équivalentes. Les jeux de données représentent les mêmes structures et valeurs métier. Les résultats sont exportés en JSON et CSV.

## 6. Méthodologie expérimentale

1. Analyser l'existant JSON et définir les besoins réels.
2. Préparer des données et des schémas équivalents.
3. Mesurer les performances sans Kafka.
4. Mesurer les performances de bout en bout avec Kafka, avec et sans compression.
5. Évaluer les quatre applications indépendantes.
6. Tester la compatibilité entre versions des contrats.
7. Répéter les tests et analyser la variabilité.
8. Comparer les résultats et les coûts de migration.

Les versions sont figées, les compilations sont réalisées en release, les conditions matérielles documentées, les configurations identiques, les données vérifiées. Les coûts d'initialisation sont distingués des coûts récurrents.

## 7. Critères de décision

| Critère | JSON | Avro | Protobuf | Thrift |
|---|---|---|---|---|
| Taille moyenne (octets) | — | — | — | — |
| Sérialisation (µs) | — | — | — | — |
| Désérialisation (µs) | — | — | — | — |
| Débit (messages/s) | — | — | — | — |
| Latence p99 (ms) | — | — | — | — |
| CPU | — | — | — | — |
| Mémoire (Mo) | — | — | — | — |
| Stockage Kafka (Mo) | — | — | — | — |
| Taille avec compression | — | — | — | — |
| Lignes de code manuel | — | — | — | — |
| Facilité de développement | — | — | — | — |
| Diagnostic | — | — | — | — |
| Évolution du schéma | — | — | — | — |
| Maintenabilité | — | — | — | — |
| Coût de migration | — | — | — | — |

Les seuils d'amélioration attendus seront définis à partir des besoins réels avant l'interprétation des résultats.

## 8. Résultats attendus

Un rapport comparatif des performances, un rapport comparatif des implémentations, une analyse des avantages et inconvénients, une évaluation des risques, une estimation de la complexité de migration et une recommandation argumentée.

## 9. Décision

La décision définitive sera prise après réalisation des expérimentations et analyse des résultats.

JSON est conservé comme format de référence pendant l'étude. Son remplacement ne sera recommandé que si les bénéfices mesurés justifient les coûts techniques et opérationnels associés.

Le statut restera Proposed jusqu'à validation de la décision. Aucun résultat de benchmark n'est disponible à ce stade.

## 10. Conséquences

Si JSON est conservé, aucune migration n'est nécessaire et la simplicité actuelle est préservée.

Si une alternative est retenue, définir une stratégie de migration progressive, garantir la compatibilité entre producteurs et consommateurs, gérer les versions des schémas, adapter les outils de diagnostic, documenter le déploiement et prévoir un retour arrière. Les anciens messages conservés par Kafka doivent rester interprétables.

## 11. Conclusion

Le choix d'un format de sérialisation doit résulter d'un compromis entre performances, consommation des ressources, simplicité de développement, maintenabilité et contraintes opérationnelles.

Un bon ADR ne sert pas à justifier un changement. Il sert à justifier un choix.

## Références techniques

- https://kafka.apache.org/documentation/
- https://avro.apache.org/docs/
- https://protobuf.dev/programming-guides/
- https://thrift.apache.org/docs/
- https://docs.rs/serde_json/
- https://docs.rs/apache-avro/
- https://docs.rs/prost/
- https://docs.rs/thrift/
