# Kafka et Rust — Analyse critique de l'ADR

Date : 3 décembre 2026

## 1. Finalité d'un ADR

Un Architecture Decision Record (ADR) conserve la trace d'une décision architecturale significative, de son contexte, des raisons qui la justifient et des conséquences acceptées.

Dans six mois ou cinq ans, un développeur doit pouvoir comprendre pourquoi une technologie a été choisie plutôt qu'une autre sans refaire toute l'analyse.

Le mot essentiel est Decision. Un ADR n'est ni un tutoriel, ni une spécification technique exhaustive, ni un rapport de benchmark.

| Question | Objectif |
|---|---|
| Quel est le contexte ? | Comprendre l'environnement technique |
| Quel est le problème ? | Comprendre pourquoi une décision est nécessaire |
| Quelles sont les contraintes ? | Identifier les limites techniques et opérationnelles |
| Quelles sont les alternatives ? | Comprendre les solutions envisageables |
| Quelle est la décision ? | Identifier le choix effectué |
| Pourquoi cette décision ? | Comprendre les arguments et preuves |
| Quelles sont les conséquences ? | Identifier les bénéfices et compromis acceptés |

## 2. Évaluation de notre ADR

Notre étude concerne les formats JSON, Apache Avro, Protocol Buffers et Apache Thrift dans un environnement Rust et Kafka. JSON est la référence actuelle, selon le contexte de l'étude ; les caractéristiques réelles des applications restent à vérifier.

| Critère | Évaluation |
|---|---|
| Contexte | Défini au niveau conceptuel |
| Problématique | Définie |
| Justification de l'étude | Définie |
| Alternatives | Identifiées |
| Méthodologie expérimentale | Définie, à valider en pratique |
| Critères de comparaison | Identifiés |
| Contraintes réelles du projet | Partielles |
| Seuils de performance | À définir |
| Résultats expérimentaux | Non disponibles |
| Décision définitive | Non prise |
| Justification définitive | Non disponible |
| Conséquences | Envisagées, non validées |

Notre document 024 constitue une base d'ADR au statut Proposed, associée à un protocole d'expérimentation. Il ne constitue pas encore une décision architecturale acceptée.

## 3. Analyse critique

### 3.1. Un document trop volumineux pour un ADR définitif

Le document 024 rassemble une explication de Kafka, une introduction à la sérialisation, une spécification de POC, un protocole de benchmark et un projet d'ADR.

Cette approche est utile pour préparer l'étude, mais l'ADR définitif devrait rester synthétique et renvoyer vers les documents détaillés, les sources et les résultats. Deux à trois pages constituent ici un objectif de concision, pas une règle universelle.

### 3.2. L'existence d'un problème n'est pas démontrée

La présence de JSON ne prouve pas l'existence d'un problème de performance.

Avant de décider, il faut rechercher :

- Une consommation CPU ou mémoire excessive.
- Une saturation du réseau ou du stockage.
- Un débit insuffisant ou du retard de consommation.
- Une latence supérieure aux exigences.
- Des difficultés de compatibilité ou d'évolution des messages.
- Des besoins futurs documentés.

L'étude est légitime même en l'absence de problème actuel, notamment pour anticiper une évolution, mais il faut distinguer les contraintes constatées des risques hypothétiques.

### 3.3. Les critères de changement ne sont pas encore définis

Exemple entièrement fictif, non issu d'un benchmark :

| Critère | JSON | Protobuf |
|---|---:|---:|
| Taille | 500 octets | 150 octets |
| Sérialisation | 3 µs | 1 µs |
| Débit | 100 000 msg/s | 150 000 msg/s |
| Complexité de développement | Faible | Moyenne |
| Coût de migration | Nul | Important |

Si le besoin réel est de 1 000 messages par seconde et que JSON satisfait toutes les autres contraintes, un débit supérieur ne suffit pas à justifier une migration.

Une amélioration technique ne constitue pas systématiquement une amélioration architecturale.

Définir avant les tests les objectifs de débit, de latence p95/p99, les budgets CPU, mémoire, réseau et stockage, les exigences de compatibilité, ainsi que les coûts de développement et d'exploitation acceptables. Les valeurs doivent provenir des besoins réels, et non être inventées.

## 4. Séparer les livrables

| Livrable | Finalité |
|---|---|
| Documentation pédagogique | Comprendre Kafka et la sérialisation |
| Analyse de l'existant | Identifier les besoins et contraintes |
| POC | Démontrer la faisabilité |
| Benchmark | Mesurer les performances |
| Rapport d'analyse | Interpréter les résultats et les compromis |
| ADR | Conserver et justifier la décision |

Les quatre applications indépendantes évaluent notamment l'expérience développeur. L'application commune de benchmark compare les quatre formats dans des conditions contrôlées. Les résultats du POC et du benchmark alimentent l'ADR sans se substituer à la décision.

## 5. Cycle de vie

| Étape | État |
|---|---|
| 1. Comprendre Kafka, Rust et JSON | Réalisé au niveau conceptuel |
| 2. Identifier les quatre alternatives | Réalisé |
| 3. Définir la méthode expérimentale | Réalisé au niveau documentaire |
| 4. Rédiger l'ADR initial | Proposed |
| 5. Analyser les applications existantes | À réaliser |
| 6. Définir les seuils de décision | À réaliser |
| 7. Développer les cinq applications Rust | À réaliser dans le cadre de cette étude |
| 8. Exécuter les benchmarks | À réaliser |
| 9. Analyser les résultats | À réaliser |
| 10. Prendre et justifier la décision | À réaliser |
| 11. Faire valider l'ADR | Accepted après validation |

Un ADR peut aussi être rejeté ou remplacé par un nouvel ADR (Superseded), selon le processus de décision retenu. Une décision acceptée ne doit pas être réécrite silencieusement pour masquer son historique.

## 6. Structure cible de l'ADR définitif

### ADR-001 — Choix du format de sérialisation des messages Kafka en Rust

- Date : à renseigner lors de la décision.
- Statut : Proposed.
- Décideurs : à identifier.

### Context

Décrire les applications, la solution JSON actuelle, les usages Kafka et la raison de l'étude. Distinguer les faits constatés des hypothèses.

### Decision drivers

Préciser les contraintes et seuils mesurables : débit, latence, ressources, compatibilité, simplicité et coûts.

### Considered options

Présenter JSON, Avro, Protobuf et Thrift Compact, ainsi que leurs avantages, inconvénients et contraintes propres à Rust.

### Evidence

Référencer les sources du POC, les versions, configurations, jeux de données, résultats de benchmark, tests de compatibilité et limites expérimentales.

### Decision

Indiquer explicitement le format retenu, son périmètre et les éventuelles exceptions. À ce stade, aucune décision définitive n'est prise ; JSON reste la référence pendant l'étude.

### Rationale

Expliquer pourquoi le format retenu satisfait les critères et pourquoi les autres options ne sont pas retenues. Distinguer les mesures objectives des appréciations qualitatives.

### Consequences

Documenter les avantages, compromis, risques, coûts de migration, contraintes de déploiement, gestion des schémas et stratégie de retour arrière si nécessaire.

### References

Pointer vers les documents détaillés et les résultats reproductibles.

## 7. Appréciation qualitative du travail actuel

| Aspect | Note indicative |
|---|---:|
| Raisonnement architectural | 9/10 |
| Démarche pédagogique | 9/10 |
| Méthodologie expérimentale | 8/10 |
| Structure comme ADR initial | 8/10 |
| Concision comme ADR | 5/10 |

Ces notes reprennent une appréciation qualitative de la démarche. Elles ne constituent ni un audit indépendant, ni une mesure objective, ni une preuve de performance.

## 8. Conclusion

Nous avons davantage documenté le chemin vers la décision que la décision elle-même. C'est normal au stade Proposed, mais insuffisant pour déclarer l'ADR Accepted.

Conserver JSON constitue une conclusion parfaitement valide si les résultats démontrent qu'il répond aux besoins et qu'une migration n'est pas justifiée.

L'ADR définitif doit permettre d'affirmer : nous avons choisi cette solution, pour ces raisons, sur la base de ces résultats, et nous acceptons ces conséquences.

Comprendre → Expérimenter → Mesurer → Comparer → Décider.

## 9. Documents complémentaires

- [022 — Étude initiale et ADR](022-kafka-serialization-rust-adr.md)
- [023 — POC Rust et benchmark](023-kafka-serialization-rust-poc-benchmark.md)
- [024 — Démarche complète et ADR proposé](024-kafka-serialization-rust-adr-demarche-decision.md)
