# 028 — Kafka, Rust et ADR : exploiter Grafana et Prometheus

## 1. Objectif

Compléter l'investigation sur les formats de sérialisation Kafka en utilisant les métriques du système existant et celles d'un POC Rust indépendant. L'objectif n'est pas de démontrer qu'un nouveau format est supérieur a priori, mais de déterminer si une modification est nécessaire et proportionnée aux besoins.

Cette documentation prolonge les documents 022 à 027. Elle propose une méthodologie, pas des résultats mesurés ni une décision définitive.

## 2. Deux sources de preuves complémentaires

```mermaid
flowchart TD
 A[API Rust existantes] --> B[Prometheus]
 B --> C[Grafana existant]
 C --> D[Profil de charge et contraintes]
 D --> E[POC Rust Kafka]
 E --> F[Prometheus du POC]
 F --> G[Grafana comparatif]
 D --> H[ADR]
 G --> H
 H --> I[Validation après déploiement éventuel]
```

Le système existant fournit les conditions opérationnelles réelles. Le POC fournit une comparaison contrôlée entre les différentes représentations des mêmes données. Les deux sources sont complémentaires, mais leurs résultats ne sont pas directement interchangeables.

## 3. Auditer les dashboards existants

Identifier les services Rust, les producteurs et consommateurs Kafka, les topics, les partitions, les groupes de consommateurs, les instances, le format actuel et les paramètres de compression et de batching.

| Métrique | Utilité pour l'ADR | Précaution |
|---|---|---|
| Messages entrants et sortants | Débit réel | Distinguer messages et objets métier |
| Taille des messages | Coût potentiel de représentation | Distinguer payload et trafic compressé |
| CPU | Ressources disponibles | Ne pas attribuer tout le CPU à la sérialisation |
| Mémoire | Contraintes de ressources | Distinguer mémoire processus et conteneur |
| Latence | Exigences temporelles | Définir les bornes exactes de mesure |
| Consumer lag | Retards de consommation | Tenir compte des partitions et groupes |
| Messages rejetés | Fiabilité | Identifier la cause des rejets |
| Trafic réseau | Coût de transmission | Isoler Kafka des autres communications |
| Nombre d'instances | Scalabilité | Comparer par instance et par service |
| Objets métier / tracks | Charge fonctionnelle | Mesurer le rapport objets/messages |

Pour chaque métrique, relever la source, le nom Prometheus réel, les labels, l'unité, le type, la fenêtre temporelle, les limites et la couverture.

Les dashboards réels n'ont pas été examinés dans cette documentation. Toute métrique absente doit être explicitement marquée non disponible.

## 4. Établir la référence opérationnelle

Observer une période représentative (par exemple sept jours si la rétention le permet), incluant charge nominale et pics. Identifier les éventuelles anomalies, variations du nombre d'instances et changements de version.

Consigner les valeurs observées, leur fenêtre temporelle, les requêtes utilisées et les exigences métier validées. Une valeur observée n'est pas automatiquement un objectif de service.

Deux situations fictives :

| Indicateur | Situation A | Situation B |
|---|---:|---:|
| Débit | 100 msg/s | 100 000 msg/s |
| CPU | 5 % | 85 % |
| Consumer lag | 0 | 50 000 messages |
| Latence | 2 ms | 200 ms |

Dans la première situation, une migration pourrait ne rien apporter d'utile. Dans la seconde, une investigation est justifiée, sans prouver que la sérialisation est responsable.

## 5. POC Rust/Kafka

Conserver une seule application et cinq scénarios : texte délimité, JSON, Avro, Protobuf, Thrift. Ajouter un scénario avec payload préencodé pour isoler le transport Kafka. Comparer les mêmes données métier et vérifier leur restitution.

Reproduire des charges nominales et de pointe issues de l'observation, avec des données synthétiques représentatives. Tester des tailles de messages et des volumes variés.

Fixer matériel, versions, partitions, réplication, acknowledgements, compression, batching, nombre d'instances et durée. Prévoir échauffement, répétitions, vérification des erreurs et mesure de la variabilité. Distinguer mesure locale d'encodage/décodage et benchmark de bout en bout.

Ne pas générer de charge expérimentale sur un environnement de production sans autorisation et protocole spécifique.

## 6. Instrumentation Prometheus du POC

Les noms suivants constituent un contrat proposé pour le POC et ne prétendent pas correspondre aux métriques existantes.

| Nom | Type | Labels proposés |
|---|---|---|
| kafka_benchmark_messages_produced_total | Counter | format |
| kafka_benchmark_messages_consumed_total | Counter | format |
| kafka_benchmark_errors_total | Counter | format, stage |
| kafka_benchmark_payload_bytes | Histogram | format |
| kafka_benchmark_encode_duration_seconds | Histogram | format |
| kafka_benchmark_decode_duration_seconds | Histogram | format |
| kafka_benchmark_end_to_end_duration_seconds | Histogram | format |
| kafka_benchmark_payload_bytes_total | Counter | format |

Exposer également les métriques CPU et mémoire du processus ou du conteneur via une instrumentation compatible. Le consumer lag doit provenir d'une mesure des offsets adaptée aux groupes et partitions testés. Ne pas utiliser des identifiants de messages ou de tracks comme labels : leur cardinalité serait excessive.

Les bornes des histogrammes doivent être adaptées aux latences et tailles attendues. La mesure de bout en bout entre machines requiert des horloges suffisamment synchronisées. Vérifier également l'impact de l'instrumentation sur les résultats.

## 7. Exemples PromQL

Débit consommé par format :

```promql
sum by (format) (rate(kafka_benchmark_messages_consumed_total[1m]))
```

Latence d'encodage p99 :

```promql
histogram_quantile(0.99, sum by (format, le) (rate(kafka_benchmark_encode_duration_seconds_bucket[1m])))
```

Latence de bout en bout p95 :

```promql
histogram_quantile(0.95, sum by (format, le) (rate(kafka_benchmark_end_to_end_duration_seconds_bucket[1m])))
```

Taille moyenne du payload :

```promql
sum by (format) (rate(kafka_benchmark_payload_bytes_sum[1m]))
/
sum by (format) (rate(kafka_benchmark_payload_bytes_count[1m]))
```

Débit d'erreurs :

```promql
sum by (format, stage) (rate(kafka_benchmark_errors_total[1m]))
```

Adapter les fenêtres à l'intervalle de collecte et à la durée des essais. Un dénominateur nul signifie absence d'échantillons, pas une taille moyenne nulle. Les quantiles issus des histogrammes sont des estimations dépendantes des buckets.

## 8. Dashboard Grafana comparatif

Créer un dashboard dédié, versionné en JSON dans le dépôt du POC, avec source Prometheus configurable et variables de sélection pertinentes.

| Section | Panels |
|---|---|
| Throughput | Débit produit et consommé, volume total |
| Latency | Encodage et décodage p50/p95/p99, latence de bout en bout |
| Payload | Taille moyenne, quantiles, octets cumulés |
| Resources | CPU, mémoire, trafic réseau |
| Reliability | Erreurs, rejets, consumer lag |
| Configuration | Format, scénario, paramètres, durée et versions |

Ne pas présenter une courbe ou un résultat fictif comme une mesure. Exporter aussi les résultats bruts ou agrégés avec les requêtes, paramètres et dates : une capture Grafana seule ne suffit pas à rendre le benchmark reproductible.

## 9. Intégration dans l'ADR

L'ADR doit synthétiser les contraintes observées, les exigences validées, les alternatives, les résultats reproductibles, les compromis et la décision. Joindre des références vers les dashboards et résultats plutôt que recopier toutes les données.

| Format | Débit | Latence p99 | Taille | CPU | Compatibilité | Complexité |
|---|---|---|---|---|---|---|
| Texte délimité | Non mesuré | Non mesuré | Non mesuré | Non mesuré | À évaluer | À évaluer |
| JSON | Non mesuré | Non mesuré | Non mesuré | Non mesuré | À évaluer | À évaluer |
| Avro | Non mesuré | Non mesuré | Non mesuré | Non mesuré | À évaluer | À évaluer |
| Protobuf | Non mesuré | Non mesuré | Non mesuré | Non mesuré | À évaluer | À évaluer |
| Thrift | Non mesuré | Non mesuré | Non mesuré | Non mesuré | À évaluer | À évaluer |

La maintenabilité, l'évolution des schémas, les dépendances, la compatibilité des consommateurs et le coût de migration restent des critères au même titre que les performances. Fixer les critères d'acceptation avant de comparer les résultats.

## 10. Les trois rôles de Grafana

- Avant la décision : observer le système et identifier les contraintes réelles.
- Pendant l'investigation : comparer les alternatives dans le POC instrumenté.
- Après la décision : vérifier les bénéfices et détecter les régressions après un éventuel déploiement.

Si une migration est retenue, définir un déploiement progressif, les seuils de surveillance, les conditions de retour arrière et une comparaison avant/après à charge équivalente.

## 11. Démarche complète en 14 étapes

1. Analyser l'architecture existante.
2. Identifier la sérialisation actuelle.
3. Auditer les dashboards Grafana.
4. Identifier les volumes et contraintes réelles.
5. Définir les exigences et critères d'acceptation.
6. Étudier les cinq stratégies de sérialisation.
7. Développer le POC Rust/Kafka.
8. Instrumenter le POC avec Prometheus.
9. Créer le dashboard Grafana comparatif.
10. Exécuter les benchmarks reproductibles.
11. Comparer les résultats aux besoins réels.
12. Analyser les coûts et conséquences.
13. Rédiger l'ADR.
14. Faire valider la décision et prévoir sa vérification opérationnelle.

## 12. Publication et confidentialité

Les exemples de cette documentation sont génériques. Ne pas publier sur un dépôt public les métriques internes, adresses, noms de services, données métier sensibles, captures ou configurations confidentielles. Conserver les preuves réelles dans les espaces autorisés.

## Conclusion

Observer, expérimenter, décider, vérifier.

Grafana aide à objectiver le besoin et à contrôler les conséquences d'une décision. Prometheus fournit les séries temporelles exploitées par Grafana. Ni l'un ni l'autre ne démontre à lui seul la causalité d'un problème de performance.

Conserver le format actuel reste une décision valide si les exigences sont satisfaites et que les bénéfices d'une migration ne justifient pas sa complexité. L'ADR doit expliquer cette décision autant qu'il expliquerait une migration.
