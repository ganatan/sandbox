# 029 — Kafka, Rust, Prometheus et Grafana : synthèse finale de la démarche ADR

## 1. Objectif

Déterminer quelle stratégie de sérialisation des messages Kafka répond aux besoins réels du système avec le minimum de complexité nécessaire.

Cette documentation synthétise les documents 022 à 028. Elle définit le plan d'investigation final, et non une décision déjà validée. Aucune mesure réelle n'est disponible dans ce document.

Les quatre formats principaux étudiés sont JSON, Avro, Protobuf et Thrift. Le maintien du format existant constitue une alternative à part entière. Un scénario de référence avec octets préencodés, et éventuellement un encodage manuel minimal, peut compléter les quatre scénarios sans être considéré comme un framework supplémentaire.

## 2. Vue d'ensemble

```mermaid
flowchart TD
 A[API et Kafka en production] --> B[Prometheus de production]
 B --> C[Grafana de production]
 C --> D[Profil de charge et exigences]
 D --> E[POC Rust Kafka indépendant]
 E --> F[JSON]
 E --> G[Avro]
 E --> H[Protobuf]
 E --> I[Thrift]
 F --> J[Prometheus expérimental]
 G --> J
 H --> J
 I --> J
 J --> K[Grafana comparatif]
 K --> L[Analyse des résultats]
 D --> L
 L --> M[ADR et décision motivée]
 M --> N[Validation opérationnelle si changement]
```

La production sert à comprendre le besoin. Le POC sert à comparer les solutions. L'ADR sert à justifier la décision.

## 3. Phase 1 — Observer la production

Exploiter les dashboards Grafana existants en lecture seule. Identifier les producteurs, consommateurs, topics, partitions, groupes de consommateurs, instances et le format réellement utilisé.

| Indicateur | Objectif |
|---|---|
| Messages entrants et sortants | Débit nominal et pics |
| Taille des messages | Volume des données échangées |
| Latence | Temps de traitement et contraintes temporelles |
| CPU et mémoire | Ressources consommées |
| Consumer lag | Retard de consommation |
| Erreurs et rejets | Fiabilité |
| Trafic réseau | Coût des échanges |
| Nombre d'instances | Scalabilité |
| Objets métier traités | Charge fonctionnelle |

Choisir une fenêtre représentative, par exemple sept jours si la rétention le permet. Relever les sources, requêtes PromQL, unités, labels, dates, percentiles et changements de configuration. Distinguer les exigences métier validées des valeurs simplement observées.

Les métriques manquantes doivent être signalées. Un CPU élevé ou un consumer lag important ne prouve pas que la sérialisation est responsable. Si nécessaire, compléter l'analyse par une instrumentation ciblée ou du profiling autorisé.

Livrable : profil de charge et contraintes documentées, sans modification de production pour cette première phase lorsque les métriques sont disponibles.

## 4. Phase 2 — Développer une application Rust indépendante

Une seule base de code Rust, avec un producteur, un consommateur, un modèle métier commun et quatre implémentations de sérialisation.

| Format | Topic expérimental proposé |
|---|---|
| JSON | benchmark-json |
| Avro | benchmark-avro |
| Protobuf | benchmark-protobuf |
| Thrift | benchmark-thrift |

Les quatre topics appartiennent au même environnement expérimental Kafka et utilisent des paramètres équivalents. Le choix du format doit être configurable. Les contrats et schémas sont versionnés. Vérifier la restitution des mêmes valeurs métier pour chaque format, en tenant compte des différences de types numériques et de champs optionnels.

```mermaid
flowchart LR
 A[Modèle Rust commun] --> B[Encodeur sélectionné]
 B --> C[Topic Kafka dédié]
 C --> D[Décodeur correspondant]
 D --> E[Validation des données]
 B --> F[Prometheus]
 D --> F
 E --> F
 C -. Métriques Kafka via exporteur .-> F
 F --> G[Grafana expérimental]
```

L'application Rust expose ses métriques. Prometheus les collecte ainsi que les métriques Kafka et ressources disponibles via des exporteurs adaptés. Grafana interroge Prometheus.

## 5. Phase 3 — Infrastructure locale

| Composant | Responsabilité |
|---|---|
| Rust | Génération des données, encodage, production, consommation, décodage, validation et instrumentation |
| Kafka | Transport, stockage et distribution |
| Prometheus | Collecte des séries temporelles |
| Grafana | Visualisation et comparaison |
| Podman Compose | Démarrage reproductible de l'infrastructure |

Exemple de commande, sous réserve de disponibilité de Podman Compose et des images nécessaires :

```bash
podman compose up -d
cargo build --release
```

Le POC doit être isolé de la production. Utiliser des données synthétiques représentatives et des images et dépendances autorisées, notamment en environnement sans accès Internet externe. Aucun test de charge en production sans autorisation explicite.

## 6. Arborescence proposée

```text
kafka-serialization-benchmark/
├── src/
│   ├── main.rs
│   ├── config/
│   ├── models/
│   ├── kafka/
│   │   ├── producer.rs
│   │   └── consumer.rs
│   ├── serialization/
│   │   ├── json.rs
│   │   ├── avro.rs
│   │   ├── protobuf.rs
│   │   └── thrift.rs
│   ├── benchmark/
│   └── metrics/
├── schemas/
├── prometheus/
│   └── prometheus.yml
├── grafana/
│   ├── dashboards/
│   └── provisioning/
├── docs/
│   ├── production-analysis.md
│   ├── benchmark-methodology.md
│   └── adr-001.md
├── results/
├── Cargo.toml
├── Cargo.lock
├── compose.yml
└── README.md
```

Cette arborescence est une proposition, pas un dépôt déjà implémenté. Les détails de génération de code et dépendances seront adaptés aux bibliothèques effectivement retenues.

## 7. Phase 4 — Mesurer et visualiser

Le dashboard Grafana expérimental doit présenter les quatre formats avec des couleurs, unités et conventions stables, ainsi que des filtres par format et période d'essai.

| Panel | Mesure |
|---|---|
| Throughput | Messages produits et consommés par seconde |
| Payload size | Taille moyenne et distribution des payloads |
| Encoding latency | Temps d'encodage p50/p95/p99 |
| Decoding latency | Temps de décodage p50/p95/p99 |
| End-to-end latency | Latence entre émission et consommation validée |
| CPU | Ressources CPU du producteur et du consommateur |
| Memory | Mémoire utilisée |
| Errors | Erreurs de production, consommation, encodage et décodage |
| Consumer lag | Retards par groupe et partition |

La consommation CPU et mémoire doit être attribuée au scénario effectivement exécuté. Si producteur et consommateur sont dans le même processus, les métriques du processus ne permettent pas automatiquement de distinguer leur coût.

Exemples PromQL avec les noms de métriques proposés dans le document 028 :

```promql
sum by (format) (rate(kafka_benchmark_messages_consumed_total[1m]))
```

```promql
histogram_quantile(0.99, sum by (format, le) (rate(kafka_benchmark_encode_duration_seconds_bucket[1m])))
```

```promql
sum by (format) (rate(kafka_benchmark_payload_bytes_sum[1m]))
/
sum by (format) (rate(kafka_benchmark_payload_bytes_count[1m]))
```

Ces requêtes supposent que les métriques correspondantes sont implémentées et collectées. Les fenêtres doivent être adaptées à la fréquence de collecte et aux durées de test.

## 8. Protocole expérimental

Exécuter les quatre formats séparément par défaut pour éviter la concurrence sur les ressources. Comparer les périodes d'essai correspondantes ou les résultats agrégés exportés, plutôt que des courbes simultanées issues de scénarios non simultanés.

- Même modèle métier, mêmes données, même nombre de messages.
- Même matériel, versions, nombre de partitions, réplication, compression, batching, acknowledgements et nombre d'instances.
- Compilation Rust en mode release.
- Échauffement, durée identique, répétitions et ordre des scénarios alterné.
- Charges nominales et de pointe issues de l'observation de production.
- Mesures locales d'encodage/décodage et mesures de bout en bout séparées.
- Contrôle de la restitution des données, erreurs et éventuelles pertes ou duplications.
- Mesure optionnelle du transport seul avec payload préencodé, en précisant que le coût de sérialisation en est exclu.
- Conservation des paramètres, versions, requêtes et résultats bruts ou agrégés dans results/.

Distinguer la taille du payload de la taille réellement transmise après compression. Pour une mesure entre machines, vérifier la synchronisation des horloges. Les conclusions doivent préciser les limites de représentativité du POC par rapport à la production.

## 9. Phase 5 — Comparer

| Format | Débit | Taille | Latence p99 | CPU | Mémoire | Évolution du contrat | Complexité |
|---|---|---|---|---|---|---|---|
| JSON | Non mesuré | Non mesuré | Non mesuré | Non mesuré | Non mesuré | À évaluer | À évaluer |
| Avro | Non mesuré | Non mesuré | Non mesuré | Non mesuré | Non mesuré | À évaluer | À évaluer |
| Protobuf | Non mesuré | Non mesuré | Non mesuré | Non mesuré | Non mesuré | À évaluer | À évaluer |
| Thrift | Non mesuré | Non mesuré | Non mesuré | Non mesuré | Non mesuré | À évaluer | À évaluer |

La décision ne repose pas uniquement sur les performances. Examiner aussi la compatibilité des producteurs et consommateurs, l'évolution des schémas, le coût des dépendances, la disponibilité des bibliothèques Rust, le diagnostic des erreurs, le coût opérationnel et la migration.

Un Schema Registry éventuel doit être justifié séparément : Kafka ne l'impose pas.

## 10. Phase 6 — Rédiger l'ADR final

L'ADR doit être concis et renvoyer vers les preuves détaillées.

| Section | Contenu |
|---|---|
| Status | Proposed, puis Accepted uniquement après validation |
| Context | Architecture existante, besoins et contraintes |
| Decision drivers | Critères et objectifs validés |
| Alternatives | Maintien de l'existant, JSON, Avro, Protobuf, Thrift |
| Evidence | Observations de production et benchmarks reproductibles |
| Decision | Choix motivé ou maintien de l'existant |
| Consequences | Bénéfices, coûts, risques, limites |
| Validation | Déploiement éventuel, surveillance, retour arrière |
| References | Documents, résultats, dashboards et versions |

Ne pas inventer de résultats ni de seuils. Si les preuves sont insuffisantes, conserver un statut Proposed et documenter les mesures restantes.

## 11. Phase 7 — Vérifier les conséquences

Si une migration est retenue, définir un plan progressif, une stratégie de compatibilité entre producteurs et consommateurs, des critères d'acceptation et des conditions de retour arrière.

Réutiliser Grafana de production après déploiement pour comparer les mêmes indicateurs sur des charges comparables. Surveiller les erreurs, latences, débits et ressources.

Si aucun changement n'est justifié, documenter la décision de conserver l'existant et les conditions qui conduiraient à la réévaluer.

## 12. Livrables et critères de fin

| Livrable | Critère de fin |
|---|---|
| Analyse production | Métriques disponibles, contraintes et lacunes documentées |
| POC Rust | Quatre formats fonctionnels avec tests de restitution |
| Infrastructure | Kafka, Prometheus et Grafana démarrables de manière reproductible |
| Dashboard | Comparaison des scénarios et indicateurs mesurés |
| Résultats | Données, paramètres, dates et limites conservés |
| ADR | Décision argumentée, conséquences et validation définies |

## 13. Confidentialité

Le dépôt public ne doit contenir ni mesures internes non autorisées, ni adresses, ni noms de services sensibles, ni captures de production, ni données métier confidentielles. Les preuves opérationnelles réelles restent dans les espaces autorisés.

## 14. Documents précédents

- [022 — ADR Kafka/Rust](022-kafka-serialization-rust-adr.md)
- [023 — POC et benchmark](023-kafka-serialization-rust-poc-benchmark.md)
- [024 — Démarche de décision](024-kafka-serialization-rust-adr-demarche-decision.md)
- [025 — Analyse critique](025-kafka-serialization-rust-adr-analyse-critique.md)
- [026 — Prompt OpenCode](026-kafka-serialization-rust-opencode-prompt-adr.md)
- [027 — Pourquoi sérialiser et quand rester simple](027-kafka-serialisation-pourquoi-et-alternative-minimale.md)
- [028 — Grafana et Prometheus](028-kafka-serialization-rust-adr-grafana-prometheus.md)

## Conclusion

Observer → Comprendre → Expérimenter → Mesurer → Visualiser → Comparer → Décider → Vérifier.

Grafana de production permet d'évaluer la situation réelle. L'application Rust/Kafka permet d'expérimenter les quatre formats. Prometheus collecte les métriques. Grafana expérimental visualise les différences. L'ADR justifie la décision en tenant compte des résultats et des coûts.

Le succès du projet n'est pas l'adoption d'une nouvelle technologie. C'est l'obtention d'une décision architecturale fondée sur des preuves, y compris si cette décision consiste à ne rien changer.
