# 049 — Piloter un benchmark Rust HTTP et Kafka avec Clap et Angular

**Statut** — Proposition d’architecture. Les commandes et les routes décrivent l’interface à implémenter. Aucun résultat de performance n’a été mesuré dans ce guide.

## 1. Deux façons de lancer la même campagne

En réunion, on choisit les scénarios dans Angular et on suit les réceptions en direct. Dans GitLab CI, on lance la même campagne depuis un terminal et on archive les résultats. Pour comparer les deux exécutions, on conserve la configuration effective, la révision Git et les paramètres de l’environnement.

Clap est la bibliothèque Rust qui analyse les arguments de la ligne de commande. Le programme `benchmark` utilise ces arguments pour construire une requête HTTP. Angular construit la même requête depuis un formulaire. L’orchestrateur Rust valide la configuration et exécute la campagne, même si le navigateur se ferme.

```mermaid
flowchart TD
    UI[Angular] -->|REST| O[Orchestrateur Rust Axum]
    CLI[CLI Rust avec Clap] -->|REST| O
    O -->|Progression SSE| UI
    O -->|Déclenchement| A[Service A]
    O -->|Préparation et résultats| B[Service B]
    A -->|POST /medias| B
    A -->|Publication| K[Kafka]
    K -->|Consommation| B
```

Seul le trajet de A vers B entre dans la mesure de latence. Le pilotage, la collecte Prometheus, l’affichage Grafana et l’export sont hors chronométrage.

## 2. Lancer les scénarios

Prérequis de la cible locale — Kafka est disponible, les topics existent, B écoute en HTTP et ses partitions Kafka sont assignées. A et l’orchestrateur sont prêts. L’API de pilotage écoute sur `http://localhost:3000`.

### Depuis le terminal

Pour vérifier un seul scénario avant la campagne complète, envoyer 1 000 messages Kafka en Protobuf.

```bash
benchmark --transport kafka --format protobuf --count 1000 --wait
```

Pour lancer les six combinaisons avec une répétition et dix envois simultanés au maximum par scénario, utiliser la commande suivante.

```bash
benchmark --all --count 1000 --concurrency 10 --iterations 1 --wait
```

| Transport | JSON | Avro | Protobuf |
|---|---|---|---|
| HTTP | POST JSON | POST Avro binaire | POST Protobuf binaire |
| Kafka | Message JSON | Message Avro binaire | Message Protobuf binaire |

Clap contrôle les valeurs admises et les options incompatibles. Le serveur applique les mêmes règles à tous les clients. Le mode `--all`, la paire `--transport` et `--format`, et le mode `--config` sont exclusifs.

### Depuis Angular

1. Cocher HTTP, Kafka et les trois formats dans la page Scénarios.
2. Saisir le nombre de messages, la concurrence, le préchauffage, les répétitions et le délai maximal.
3. Cliquer sur **Lancer**. L’API renvoie immédiatement un identifiant de campagne.
4. Suivre les compteurs par scénario et par répétition. Par exemple, 750 émissions et 720 réceptions valides sur 1 000 donnent 72 % de progression côté réception.
5. Ouvrir les résultats, exporter le CSV ou retrouver la campagne dans l’historique.

Le bouton **Arrêter** demande à l’orchestrateur de suspendre tout nouvel envoi et de conserver les mesures partielles. Les messages déjà publiés peuvent encore arriver.

### Depuis GitLab CI

Versionner le fichier proposé `scenarios.toml` avec le projet.

```toml
transports = ["http", "kafka"]
formats = ["json", "avro", "protobuf"]
count = 1000
warmup = 100
concurrency = 10
iterations = 5
timeoutSeconds = 60
```

```bash
benchmark --config scenarios.toml --wait --output results/
```

Avec `--wait`, la CLI attend un état terminal. Elle renvoie zéro si toutes les répétitions sont complètes et valides, un code non nul en cas d’erreur, d’arrêt ou de délai dépassé. Sans cette option, elle affiche l’identifiant dès acceptation. Le job CI archive la configuration, les résultats JSON et le résumé CSV, y compris en cas d’échec.

## 3. Contrat de pilotage

| Méthode | Route | Rôle |
|---|---|---|
| POST | `/benchmarks` | Valider et démarrer une campagne |
| GET | `/benchmarks` | Consulter l’historique |
| GET | `/benchmarks/{id}` | Relire l’état et les compteurs |
| GET | `/benchmarks/{id}/events` | Suivre les mises à jour SSE |
| POST | `/benchmarks/{id}/stop` | Demander l’arrêt |
| GET | `/benchmarks/{id}/results` | Récupérer les mesures agrégées en JSON |
| GET | `/benchmarks/{id}/export` | Télécharger le CSV |

Exemple de corps envoyé à `POST /benchmarks` pour reproduire le fichier TOML.

```json
{
  "transports": ["http", "kafka"],
  "formats": ["json", "avro", "protobuf"],
  "count": 1000,
  "warmup": 100,
  "concurrency": 10,
  "iterations": 5,
  "timeoutSeconds": 60
}
```

Réponse proposée avec le statut HTTP `202 Accepted`.

```json
{
  "id": "run-001",
  "status": "queued",
  "scenarioCount": 6,
  "expectedMeasured": 30000
}
```

L’orchestrateur refuse une deuxième campagne concurrente sur le même environnement avec `409 Conflict`. Il conserve les états et les résultats dans un répertoire par campagne. Après reconnexion, Angular recharge l’état courant puis reprend le flux SSE. Une mise à jour agrégée toutes les 500 ms suffit pour l’écran.

## 4. Simuler la charge et vérifier la réception

On génère les données métier avant le chronométrage et on rejoue le même jeu de données dans chaque scénario. Les échanges HTTP et Kafka sont réels.

```json
{
  "id": 1000,
  "title": "Dune",
  "releaseDate": "2021-09-15"
}
```

Pour chaque répétition, exécuter les six scénarios séparément et faire tourner leur ordre. Pour chaque scénario, procéder ainsi.

1. Préparer B avec l’identifiant de campagne, le scénario, la répétition et le nombre attendu. Attendre sa confirmation.
2. Faire passer 100 messages de préchauffage et attendre leur réception. Isoler ces messages avec un identifiant de phase.
3. Demander à A d’émettre 1 000 messages mesurés. Limiter à dix les requêtes HTTP en attente de réponse ou les publications Kafka en attente de confirmation.
4. Sur B, désérialiser puis vérifier le contenu. Compter une seule réception valide par identifiant. Enregistrer séparément les doublons, erreurs et arrivées tardives.
5. Attendre la fin des envois et les 1 000 réceptions valides distinctes, ou arrêter après 60 secondes à compter du premier envoi mesuré. Signaler toute répétition incomplète.
6. Sauvegarder les mesures avant de passer au scénario suivant.

Avec cinq répétitions, on attend **30 000 messages mesurés** et **3 000 messages de préchauffage**. Un ACK Kafka confirme la publication selon le réglage `acks`. Seul B peut confirmer la désérialisation.

## 5. Où placer les chronomètres ?

| Instant | Service | Point de mesure |
|---|---|---|
| T0 | A | Juste avant la sérialisation |
| T1 | A | Dès que le tableau d’octets est prêt |
| T2 | B | Corps HTTP complet ou message Kafka disponible, avant décodage |
| T3 | B | Dès que le décodage est terminé |
| T4 | A | Réponse HTTP 204 reçue, après traitement sur B |

Transmettre dans les en-têtes HTTP ou Kafka les identifiants de campagne, scénario, répétition, phase et message, ainsi que T0 et T1 pour les mesures interprocessus. Garder ces métadonnées hors du contenu métier. Prendre T2 avant de lire les en-têtes et isoler le décodage avec un chronomètre local si leur lecture intervient avant celui-ci.

| Indicateur | Calcul | Interprétation |
|---|---|---|
| Sérialisation | T1 − T0 | Coût local sur A |
| Acheminement | T2 − T1 | En-têtes, client, files d’attente, transport et réception |
| Décodage | Durée locale autour du décodeur | Coût local sur B |
| Latence applicative commune | T3 − T0 | De la donnée métier au résultat décodé |
| Aller-retour HTTP | T4 − T0 | Durée vue par le client HTTP |
| Confirmation Kafka | ACK reçu − T1 | Durée vue par le producteur |

Utiliser `std::time::Instant` pour les durées locales. Pour T3 − T0 et T2 − T1, utiliser des horodatages comparables sur une même machine, par exemple une horloge monotone commune sous Linux. Ne pas transmettre un `Instant` Rust brut. Sur plusieurs machines, quantifier l’incertitude de synchronisation avant de publier une latence aller simple. Si elle est trop grande, conserver uniquement les durées locales fiables.

Exemple fictif avec T0 = 0 µs, T1 = 10 µs, T2 = 310 µs et T3 = 325 µs. La latence applicative vaut 325 µs. Les 300 µs d’acheminement incluent les files d’attente et le traitement des bibliothèques de transport.

## 6. Interpréter le rapport

- Publier P50, P95 et P99 par scénario et par répétition. Pour un percentile global, fusionner les histogrammes compatibles ou recalculer sur les échantillons bruts.
- Calculer le débit de bout en bout avec le nombre de réceptions valides distinctes divisé par la durée entre le premier T0 et le dernier T3, en secondes, sur horloge commune.
- Mesurer la taille des données sérialisées séparément du trafic réseau. Pour Avro, encoder chaque donnée avec un schéma préchargé, sans fichier conteneur par message.
- Afficher les erreurs, doublons et messages manquants à côté des latences. Écarter les campagnes incomplètes du classement.
- Relever CPU et mémoire par processus avec Prometheus et Grafana. Conserver les histogrammes du benchmark pour les campagnes trop courtes pour l’intervalle de collecte.
- Consigner les versions, le matériel, le mode Rust release, la réutilisation des connexions HTTP, les partitions Kafka, les réglages de compression, `acks`, `linger.ms` et la taille des lots.

Dix publications Kafka en attente de confirmation et dix requêtes HTTP en attente de réponse peuvent produire des débits très différents. Pour isoler l’effet du format, comparer d’abord JSON, Avro et Protobuf à transport constant. Pour comparer les transports à charge égale, ajouter une campagne à débit d’émission imposé et vérifier le débit réellement atteint.

## 7. Ordre de réalisation

1. Valider HTTP JSON de bout en bout avec la CLI, l’orchestrateur et les deux services Rust.
2. Ajouter Kafka JSON et vérifier qu’une réception manquante déclenche bien le délai maximal.
3. Ajouter Avro et Protobuf, puis contrôler l’égalité des objets décodés dans les six scénarios.
4. Brancher Angular sur la même API et vérifier qu’une campagne continue après fermeture du navigateur.
5. Automatiser les répétitions, les exports GitLab CI et le suivi Grafana.

## Documents associés

- [044 — ADR Kafka et benchmark de sérialisation](044-adr-kafka-serialization-benchmark.md)
- [047 — Groupes de consommateurs, partitions et offsets](047-kafka-consumer-groups-partitions-offsets.md)
