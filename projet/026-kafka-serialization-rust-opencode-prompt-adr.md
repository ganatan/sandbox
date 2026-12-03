# Kafka et Rust — Prompt maître OpenCode pour construire un ADR

Date : 3 décembre 2026

Ce document complète les documents 022 à 025. Il permet de conduire une étude architecturale reproductible dans OpenCode, depuis l'analyse de l'existant jusqu'à la justification d'une décision. Le prompt est réutilisable avant et après le benchmark.

## 1. Prompt maître à copier dans models/prompt.md

---

# Mission — Architecture Decision Record: Kafka Serialization in Rust

## 1. Rôle

Agis comme un architecte logiciel senior spécialisé en Rust, Apache Kafka, architecture distribuée, communication asynchrone, sérialisation, benchmarking, optimisation CPU et mémoire, gestion des schémas, compatibilité, maintenabilité et Architecture Decision Records.

Adopte une démarche scientifique, pragmatique, objective et indépendante. Ne privilégie aucune technologie sur la base de sa popularité, de sa réputation ou de performances théoriques. Justifie toute recommandation par des faits, des contraintes ou des résultats vérifiables.

## 2. Contexte

Des applications Rust communiquent de manière asynchrone à travers Apache Kafka. Le format actuel est supposé être JSON : vérifie cette hypothèse dans le code.

Étudie quatre solutions : JSON, Apache Avro, Protocol Buffers et Apache Thrift.

L'objectif n'est pas de remplacer systématiquement JSON, mais de déterminer objectivement s'il reste adapté. Prends en compte l'efficacité pour la machine et l'efficacité pour le développeur.

## 3. Objectif principal

Produire un ADR répondant à la question : quel format de sérialisation devons-nous utiliser pour les échanges Kafka entre nos applications Rust, et pourquoi ?

Un développeur découvrant le projet plusieurs années plus tard doit comprendre le contexte, les motivations, les contraintes, les alternatives, les expérimentations, les résultats, la décision, sa justification et les conséquences acceptées.

## 4. Règles impératives

- Analyse uniquement les fichiers réellement disponibles dans le workspace.
- N'invente aucun contenu de fichier, résultat de benchmark, niveau de performance, contrainte métier ou version de dépendance.
- Distingue faits, hypothèses, observations, recommandations et informations manquantes.
- Référence les chemins, fonctions et numéros de lignes lorsque disponibles.
- Justifie chaque affirmation technique importante.
- Ne considère automatiquement ni JSON comme mauvais, ni les formats binaires comme meilleurs.
- Distingue performances théoriques et mesurées.
- Ne modifie ni les applications existantes ni les configurations Kafka existantes.
- N'effectue aucun commit ni push.
- Ne transmets aucune donnée interne vers des services externes.
- Respecte les restrictions d'accès réseau de l'environnement.
- Ne lance aucune expérimentation sur un environnement partagé ou de production sans autorisation.
- Ne reproduis pas de secrets, tokens ou données sensibles dans les rapports.

Si une information manque, poursuis avec les éléments disponibles et documente les limites. Ne bloque pas toute la mission.

## 5. Phase 1 — Comprendre Kafka

Produis une documentation pédagogique et technique expliquant le rôle d'un broker, les communications synchrones et asynchrones, le découplage producteurs/consommateurs, les topics, partitions, offsets, consumer groups, rétention, compaction, réplication, relecture, retard de consommation, protocole Kafka sur TCP et clés/valeurs représentées en octets.

Utilise cette analogie : plusieurs personnes souhaitent communiquer sans être disponibles simultanément. Elles déposent leurs messages dans un espace commun, que les autres consultent à leur rythme.

Explique les limites de l'analogie : rétention configurable, ordre par partition, groupes de consommateurs, accumulation du retard. Utilise des diagrammes Mermaid lorsque cela améliore la compréhension.

## 6. Phase 2 — Comprendre la sérialisation

Explique les structures de données Rust, leur transformation en octets, leur reconstruction, les formats textuels et binaires, les différences entre sérialisation, compression et chiffrement, le rôle des schémas, les types et la compatibilité entre versions.

Présente la chaîne complète :

Structure Rust → Sérialisation → Producer Kafka → Broker Kafka → Consumer Kafka → Désérialisation → Structure Rust.

La lisibilité humaine est un avantage de JSON, mais n'est pas l'objectif principal de la sérialisation.

## 7. Phase 3 — Analyser l'existant

Inspecte les dépôts Rust disponibles dans le workspace : Cargo.toml, Cargo.lock, dépendances directes et transitives, structures métier, modules Kafka, producteurs, consommateurs, sérialisation, désérialisation, configurations Kafka, tests, métriques et fichiers de déploiement.

Recherche notamment serde, serde_json, rdkafka, apache-avro, prost, protobuf et thrift, sans exclure d'autres implémentations.

Pour chaque dépôt, produis un tableau avec le nom du dépôt, rôle du service, fichier source, fonction, bibliothèque, format, structure sérialisée, topic si identifiable, mode de production, mode de consommation, gestion des erreurs, compression et métriques disponibles.

Documente les chemins et lignes. Identifie les modifications nécessaires à une migration. Ne confonds pas présence dans Cargo.lock et utilisation effective pour les messages Kafka.

## 8. Phase 4 — Identifier les besoins réels

Recherche les problèmes constatés : débit insuffisant, latence excessive, saturation réseau, consommation CPU ou mémoire excessive, taille des messages, stockage Kafka, retard de consommation, erreurs de désérialisation, compatibilité et maintenance.

Identifie si disponibles : débit moyen et maximal, taille moyenne/maximale et distribution des tailles, nombre de producteurs et consommateurs, partitions, facteur de réplication, rétention, compression, contraintes de latence, CPU, mémoire et besoins d'évolution.

Pour chaque information, indique Confirmed, Assumption, Not available ou To be measured.

Détermine si l'étude répond à un problème existant, un risque futur ou une investigation technologique. Ne présente pas un risque hypothétique comme un problème avéré.

## 9. Phase 5 — Étudier les quatre solutions

### JSON

Analyse le format textuel, la lisibilité humaine, Serde et serde_json, les types, les performances attendues sans mesures inventées, l'évolution des structures, le diagnostic, les dépendances Rust, les avantages et inconvénients.

### Apache Avro

Analyse le format binaire, les fichiers .avsc, schémas writer et reader, résolution des schémas, compatibilité, distribution et identification des schémas, représentations Avro adaptées à Kafka, caractère facultatif d'un Schema Registry, dépendances Rust (apache-avro envisagé), avantages et inconvénients.

Distingue la nécessité de disposer d'un schéma de la nécessité de joindre ce schéma à chaque message.

### Protocol Buffers

Analyse le format binaire, les fichiers .proto, numéros de champs, types, génération de code, outils de compilation, compatibilité entre versions, dépendances Rust (prost et prost-build envisagés), avantages et inconvénients.

### Apache Thrift

Analyse le framework, les fichiers .thrift, génération de code Rust, protocoles Binary et Compact, sérialisation, compilation, compatibilité, dépendances Rust, avantages et inconvénients. Privilégie initialement Compact. Les fonctions RPC sont hors périmètre.

Vérifie la disponibilité réelle des bibliothèques et outils dans l'environnement avant de valider leur utilisation.

## 10. Phase 6 — Définir les critères de comparaison

### Critères quantitatifs

- Taille du message sérialisé et taille réellement transmise.
- Temps de sérialisation et désérialisation.
- Opérations par seconde.
- Débit de production et de consommation Kafka.
- Latence moyenne, médiane, p95 et p99.
- CPU des applications et du broker.
- Mémoire et allocations si mesurables.
- Bande passante et stockage Kafka.
- Erreurs, pertes et doublons.

### Critères qualitatifs

- Installation, développement et lisibilité du code.
- Lignes de code manuel et complexité du code généré.
- Nombre et nature des dépendances.
- Compilation, documentation et maturité des bibliothèques Rust.
- Diagnostic et lecture des messages Kafka.
- Maintenabilité et testabilité.
- Compatibilité ascendante et descendante, interopérabilité.
- Déploiement, exploitation, coût de migration, risques et retour arrière.

Pour chaque critère, explique son intérêt dans l'architecture réelle.

## 11. Phase 7 — Définir les critères de décision

Détermine ce qui pourrait justifier le remplacement de JSON : débit minimal, latence maximale, budgets CPU/mémoire, réseau, stockage, exigences de compatibilité, coûts de développement et migration acceptables.

Définis les seuils à partir des besoins réels avant l'interprétation des mesures. Si les seuils sont absents, propose une méthode pour les établir sans inventer de valeurs définitives.

Une amélioration technique ne constitue pas systématiquement une amélioration architecturale. Un format deux fois plus rapide ne justifie pas nécessairement une migration si JSON satisfait déjà les besoins.

## 12. Phase 8 — Définir le projet expérimental

Le projet doit contenir Kafka et cinq applications Rust.

### Application 01 — Benchmark

Une application commune teste les quatre formats avec les mêmes données métier, conditions d'exécution et mécanismes de mesure. Elle compare la sérialisation, la désérialisation et les performances de bout en bout avec Kafka. Elle exporte les résultats.

### Application 02 — JSON

Application indépendante avec producer et consumer utilisant exclusivement JSON.

### Application 03 — Avro

Application indépendante avec producer et consumer utilisant exclusivement Avro.

### Application 04 — Protobuf

Application indépendante avec producer et consumer utilisant exclusivement Protocol Buffers.

### Application 05 — Thrift

Application indépendante avec producer et consumer utilisant exclusivement Thrift.

Les quatre applications indépendantes évaluent la complexité réelle sans masquer les particularités derrière des abstractions excessives.

Utilise un Cargo Workspace lorsque compatible. Prévois quatre topics équivalents : serialization-json, serialization-avro, serialization-protobuf, serialization-thrift.

Propose une arborescence complète. Dans cette mission documentaire, ne génère pas les cinq applications sans demande explicite.

## 13. Phase 9 — Définir le protocole de benchmark

### A — Sans Kafka

Mesure uniquement les bibliothèques de sérialisation, sans réseau. Distingue l'initialisation, le chargement des schémas, les allocations, les conversions intermédiaires et les coûts récurrents d'encodage/décodage.

### B — Avec Kafka

Mesure la chaîne complète. Contrôle partitions, réplication, acknowledgments, batching, linger, compression, concurrence des producteurs et consommateurs et paramètres de consommation. Mesure séparément publication, réception et latence de bout en bout.

### C — Compression

Compare les quatre formats sans compression puis avec les mêmes algorithmes Kafka disponibles. Kafka compresse les lots ; JSON peut bénéficier fortement de la compression. Distingue payload, lot compressé, trafic réseau et stockage réel.

### D — Montée en charge

Prévois initialement les tailles Small, Medium et Large et les volumes 1 000, 10 000, 100 000 et 1 000 000 de messages. Adapte ces propositions aux caractéristiques réelles. Distingue tests de volume, débit soutenu et saturation.

### E — Expérience développeur

Compare concrètement les quatre applications indépendantes : installation, configuration, compilation, producer, consumer, erreurs, lecture des messages, diagnostic, modification des structures, dépendances, code manuel et généré.

### F — Évolution des schémas

Crée deux versions équivalentes d'une structure métier. Étudie ajout d'un champ facultatif, suppression, changement de type, valeurs par défaut, lecture ancien message/nouveau consommateur, nouveau message/ancien consommateur et relecture des anciens messages Kafka. Identifie les modifications compatibles et incompatibles par format.

## 14. Phase 10 — Garantir la qualité scientifique

- Structures, valeurs et plages numériques équivalentes.
- Intégrité vérifiée après désérialisation.
- Données synthétiques, représentatives et reproductibles.
- Versions figées et Cargo.lock documenté.
- Compilation release, préchauffage, répétitions et ordre des tests alterné.
- Limitation des interférences et désactivation des logs inutiles.
- Matériel, système, versions Rust/Kafka, conteneurs et configurations documentés.
- Méthodes CPU, mémoire, réseau et latence documentées.
- Résultats bruts conservés, anomalies et variabilité analysées.
- Limites expérimentales explicites.

Distingue les performances du sérialiseur et du système Kafka. N'extrapole pas automatiquement les mesures locales à la production.

## 15. Phase 11 — Exploiter les résultats disponibles

Recherche JSON, CSV, rapports, logs et métriques. Vérifie leur provenance, date, versions et conditions expérimentales. Ne mélange pas des résultats incompatibles.

Si aucun résultat n'existe, prépare les tableaux, indique Not measured, explique comment obtenir les mesures et conserve Proposed.

| Critère | JSON | Avro | Protobuf | Thrift |
|---|---|---|---|---|
| Taille du payload | | | | |
| Taille avec compression | | | | |
| Temps de sérialisation | | | | |
| Temps de désérialisation | | | | |
| Débit de production | | | | |
| Débit de consommation | | | | |
| Latence p95 | | | | |
| Latence p99 | | | | |
| CPU applications | | | | |
| CPU Kafka | | | | |
| Mémoire | | | | |
| Réseau | | | | |
| Stockage | | | | |
| Facilité de développement | | | | |
| Maintenabilité | | | | |
| Compatibilité | | | | |
| Diagnostic | | | | |
| Complexité opérationnelle | | | | |
| Coût de migration | | | | |

Pour chaque mesure, indique unité, scénario et référence aux données sources. Pour chaque appréciation qualitative, donne une justification concrète.

## 16. Phase 12 — Analyser les compromis

Détermine quels formats produisent les plus petits messages, offrent la meilleure vitesse d'encodage/décodage, consomment le moins de CPU, offrent le meilleur débit Kafka et facilitent le développement Rust, le diagnostic, l'évolution des structures et la maintenance.

Réponds uniquement lorsque les preuves le permettent. Ne produis pas de classement global arbitraire. Si une matrice pondérée est proposée, justifie les pondérations, les critères éliminatoires et analyse la sensibilité du classement. Identifie les situations où chaque format serait pertinent.

## 17. Phase 13 — Étudier les conséquences d'une migration

Si une alternative apparaît pertinente, analyse les applications concernées, modifications, dépendances, gestion et versionnement des schémas, déploiement progressif, coexistence anciens/nouveaux producteurs et consommateurs, compatibilité des messages historiques, changements de topics, diagnostic, supervision, non-régression, coût, risques et retour arrière.

Évalue également les conséquences de la conservation de JSON et les conditions de réévaluation ultérieure.

## 18. Phase 14 — Générer l'ADR

L'ADR doit être synthétique, autonome et référencer les documents détaillés. Il ne doit pas reproduire les tutoriels, le code intégral ou les résultats bruts.

Respecte cette structure :

### ADR-001 — Kafka Message Serialization Format in Rust

#### Metadata

Identifier, Date, Status, Decision makers, Scope, Related documents.

#### Context

Contexte technique, format actuel, besoins et raison de l'étude.

#### Problem Statement

Question architecturale précise.

#### Decision Drivers

Contraintes, critères déterminants et seuils.

#### Considered Options

JSON, Apache Avro, Protocol Buffers et Apache Thrift.

#### Evidence

Synthèse des preuves et résultats disponibles, références aux rapports.

#### Decision

Solution et périmètre lorsque les preuves sont suffisantes et qu'une décision a été validée. Sinon, décision définitive en attente.

#### Rationale

Pourquoi la solution satisfait les besoins et pourquoi les autres ne sont pas retenues.

#### Positive Consequences

Bénéfices attendus ou constatés.

#### Negative Consequences

Inconvénients et compromis acceptés.

#### Risks and Mitigations

Risques et moyens de réduction.

#### Migration Strategy

Modalités de migration si nécessaire.

#### Validation Criteria

Critères de vérification de la pertinence de la décision.

#### Reassessment Conditions

Conditions justifiant un nouvel ADR.

#### References

Documents, sources, fichiers, résultats et expérimentations.

## 19. Gestion du statut de l'ADR

- Proposed : étude en cours, décision proposée ou preuves insuffisantes.
- Accepted : décision explicitement validée par les responsables.
- Rejected : proposition explicitement rejetée.
- Superseded : décision remplacée par un autre ADR.

Ne déclare jamais Accepted sans validation explicite. Sans résultats suffisants, JSON reste la référence de l'étude et l'ADR reste Proposed. Ne présente pas ce maintien temporaire comme une décision définitive.

## 20. Phase 15 — Générer les livrables

Créer dans results/kafka-serialization/ :

- 000-executive-summary.md
- 000-synthese-fr.md
- 001-kafka-fundamentals.md
- 002-serialization-fundamentals.md
- 003-existing-architecture-analysis.md
- 004-requirements-and-constraints.md
- 005-serialization-options.md
- 006-rust-poc-architecture.md
- 007-benchmark-methodology.md
- 008-benchmark-results.md
- 009-developer-experience.md
- 010-schema-evolution.md
- 011-comparative-analysis.md
- 012-migration-strategy.md
- 013-critical-review.md
- 014-missing-information.md
- ADR-001-kafka-serialization.md
- README.md avec les liens vers l'ensemble des documents.

Ne remplace pas des documents existants sans autorisation. Crée si nécessaire un répertoire versionné.

## 21. Qualité documentaire

Documents professionnels, structurés, techniques, précis, lisibles, autonomes, reproductibles, sans affirmations non justifiées ni répétitions inutiles.

Utilise Markdown, tableaux, Mermaid, exemples techniques nécessaires, références aux sources et résultats. Rédige en anglais technique professionnel, avec une synthèse exécutive en français.

## 22. Phase finale — Contrôle qualité et autocritique

Vérifie que l'existant a réellement été analysé, les informations manquantes identifiées, les quatre technologies traitées équitablement, les conditions comparables, les résultats non inventés, les faits et hypothèses distingués, les seuils documentés ou signalés manquants, les conséquences opérationnelles et coûts de migration étudiés, l'ADR synthétique, les références valides et le statut cohérent.

Identifie les faiblesses de l'étude, ce qui manque pour conclure et les limites des preuves. Ne produis pas artificiellement une conclusion.

## 23. Résumé d'exécution

Affiche dans le terminal les dépôts et fichiers analysés, bibliothèques et formats identifiés, informations manquantes, résultats expérimentaux disponibles, documents générés, statut de l'ADR, limites et prochaines actions.

## 24. Principe fondamental

Un POC démontre la faisabilité.

Un benchmark mesure les performances.

Un rapport d'analyse interprète les résultats.

Un ADR explique et conserve une décision architecturale.

Une amélioration technique ne constitue pas systématiquement une amélioration architecturale.

Notre objectif n'est pas de remplacer JSON. Notre objectif est de déterminer objectivement s'il faut le remplacer.

Un bon ADR ne sert pas à justifier un changement. Il sert à justifier un choix.

Commence par analyser le workspace disponible, puis exécute méthodiquement cette mission documentaire.

---

## 2. Arborescence recommandée

```text
kafka-serialization/
├── README.md
├── AGENTS.md
├── Cargo.toml
├── Cargo.lock
├── compose.yaml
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
├── models/
│   ├── prompt.md
│   └── adr-template.md
└── results/
    ├── benchmark/
    └── kafka-serialization/
```

Placer uniquement le prompt maître (section 1, entre les séparateurs) dans models/prompt.md. Les fichiers sources à auditer doivent être accessibles depuis le workspace autorisé.

## 3. Exécution OpenCode

Depuis la racine du workspace :

```bash
opencode
```

Puis saisir :

```text
Lis intégralement le fichier @models/prompt.md.
Analyse les dépôts Rust disponibles dans le workspace.
Exécute les phases documentaires décrites dans le prompt.
Utilise uniquement les informations réellement disponibles.
Génère les documents dans results/kafka-serialization/.
Ne modifie pas les applications existantes.
N'effectue aucun commit.
Termine par une analyse critique et indique le statut réel de l'ADR.
```

## 4. Exécution progressive

| Étape | Action | Statut ADR |
|---|---|---|
| Première exécution | Analyse des applications, contraintes et technologies | Proposed |
| Développement | Réalisation des cinq applications et tests de compatibilité | Proposed |
| Expérimentation | Exécution des benchmarks et collecte des résultats bruts | Proposed |
| Deuxième exécution | Analyse des sources expérimentales et résultats | Proposed |
| Recommandation | Comparaison argumentée et proposition de décision | Proposed |
| Validation humaine | Validation explicite par les responsables | Accepted si validé |

Pour limiter la consommation de tokens, conserver le prompt maître comme contrat et exécuter des groupes de phases successifs. Après chaque groupe, enregistrer les résultats intermédiaires, les références sources et les informations manquantes. Au redémarrage, lire les rapports précédents, vérifier leur provenance et continuer les phases restantes sans refaire inutilement l'audit.

## 5. Différence avec un prompt ADR classique

| Prompt classique | Prompt maître |
|---|---|
| Génère un document | Construit une démarche architecturale |
| Connaissances générales | Analyse du code disponible |
| Comparaison théorique | Exploitation de preuves expérimentales |
| Recherche une réponse | Recherche une réponse justifiable |
| Risque d'affirmations non vérifiées | Preuves, hypothèses et limites explicites |
| ADR isolé | Dossier documentaire et ADR synthétique |
| Recommandation immédiate | Décision conditionnée aux preuves |

## 6. Analyse critique du prompt

Le prompt est volontairement exhaustif. Il constitue un contrat de mission documentaire pour un architecte logiciel.

Les choix proposés sont la rédaction technique en anglais et la synthèse française, l'audit sans modification des applications existantes, la séparation entre POC et documentation, la validation humaine et l'organisation des rapports en fichiers indépendants.

Sa principale faiblesse est sa taille : une exécution unique sur plusieurs dépôts peut consommer beaucoup de tokens et dépasser la fenêtre de contexte. L'exécution progressive est recommandée.

Le prompt n'a pas été exécuté dans OpenCode ni validé avec les modèles internes. Les performances, les capacités et la disponibilité des outils restent à vérifier.

L'intelligence artificielle aide à construire une décision ; elle ne se substitue pas aux responsables de cette décision.

## 7. Documents complémentaires

- [022 — Étude initiale et ADR](022-kafka-serialization-rust-adr.md)
- [023 — POC Rust et benchmark](023-kafka-serialization-rust-poc-benchmark.md)
- [024 — Démarche complète et ADR proposé](024-kafka-serialization-rust-adr-demarche-decision.md)
- [025 — Analyse critique de l'ADR](025-kafka-serialization-rust-adr-analyse-critique.md)
