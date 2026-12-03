# Kafka — Pourquoi sérialiser et quand rester simple ?

## Objectif

Compléter l'investigation Rust/Kafka (JSON, Avro, Protobuf, Thrift) par une remise en question du besoin de framework. Ce document prépare l'ADR ; il ne constitue pas une décision validée.

## 1. Deux API et Kafka

Kafka est un intermédiaire asynchrone qui stocke et distribue des messages. Le producteur et le consommateur peuvent progresser indépendamment, sous réserve de la rétention, des capacités et des contraintes de traitement. Kafka ne connaît pas les structures métier : les clés et valeurs des records sont des suites d'octets (ou null).

```mermaid
flowchart LR
 A[API productrice Rust] --> B[Encodage]
 B --> C[Kafka]
 C --> D[Décodage]
 D --> E[API consommatrice]
```

Une API REST ne supprime pas cette problématique : elle utilise elle aussi une représentation transmissible, souvent JSON. Le choix du transport est distinct du choix de la représentation.

## 2. Peut-on éviter la sérialisation ?

Oui, si l'application possède déjà les octets à transmettre et que le consommateur sait les interpréter, ou si elle ne fait que relayer un payload opaque. Non, si l'on souhaite transférer directement un objet métier en mémoire entre deux processus sans définir de représentation. Un pointeur ou une disposition mémoire Rust ne constitue pas un contrat portable.

```rust
let message = "Hello Kafka";
let payload = message.as_bytes();
```

Ici `as_bytes()` expose les octets UTF-8 existants sans nouvelle allocation ni conversion. Aucun framework spécialisé n'est nécessaire.

## 3. Exemple métier

```rust
struct Track {
    id: u64,
    latitude: f64,
    longitude: f64,
    speed: f64,
}
```

Représentation textuelle minimale : `1001;43.2965;5.3698;120.0`. Le contrat doit définir l'ordre des champs, leur type, les séparateurs, les erreurs, les valeurs absentes et l'évolution du format.

Représentation JSON :

```json
{"id":1001,"latitude":43.2965,"longitude":5.3698,"speed":120.0}
```

En Rust, Serde et serde_json permettent d'automatiser cette conversion. JSON est déjà une sérialisation ; il ne nécessite pas obligatoirement de schéma externe.

## 4. Alternatives

| Solution | Contrat | Avantage | Limite |
|---|---|---|---|
| Octets existants | Externe | Pas de réencodage | Applicable uniquement si payload déjà disponible |
| Texte délimité | Convention | Simple au départ | Parsing et évolution manuels |
| JSON | Convention ou JSON Schema | Lisibilité, interopérabilité | Taille et validation à mesurer |
| Avro | Schéma | Encodage binaire et résolution de schémas | Gestion des schémas |
| Protobuf | IDL | Champs numérotés et évolution encadrée | Génération et gestion du contrat |
| Thrift | IDL | Contrat typé et choix de protocoles | Outillage et complexité |

Un Schema Registry est une option d'architecture, pas une obligation imposée par Kafka. La compatibilité des schémas dépend des règles de chaque format et des changements effectués.

## 5. Benchmark Rust/Kafka

Conserver une seule application de benchmark et cinq scénarios fonctionnellement équivalents : texte délimité, JSON, Avro, Protobuf et Thrift. Le scénario texte est une référence minimale, non une recommandation de production. Une mesure supplémentaire avec octets préencodés permet d'isoler le coût du transport Kafka, sans la comparer directement à un cycle complet de sérialisation.

Utiliser les mêmes données, volumes, partitions, paramètres de compression, acknowledgements, batching, matériel et conditions de charge. Vérifier le round-trip et l'équivalence des valeurs. Attention : pour Avro, limiter les identifiants au domaine commun du long signé et du u64 Rust, ou définir explicitement une autre représentation.

Mesurer séparément : taille des payloads, temps d'encodage/décodage, latence de bout en bout (p50/p95/p99), débit soutenu, CPU, mémoire et erreurs. Répéter les mesures après échauffement. Distinguer taille du payload et trafic réel compressé. Tester aussi l'évolution des contrats (ajout de champ, lecture ancien/nouveau, données invalides) et le coût opérationnel.

## 6. Questions pour l'ADR

1. Quels besoins métier et contraintes mesurables justifient un changement ?
2. Quelle est la représentation actuelle ?
3. Le format actuel satisfait-il les objectifs de débit, latence et compatibilité ?
4. Quel bénéfice mesurable apporte chaque alternative ?
5. Quel est le coût des dépendances, de la maintenance et de la migration ?
6. Comment assurer le déploiement progressif et le retour arrière ?

L'ADR doit inclure contexte, contraintes, alternatives, résultats, décision motivée, conséquences et conditions de réévaluation. Les résultats non disponibles doivent rester explicitement non mesurés.

## Conclusion

La question n'est pas « Quel framework faut-il installer ? » mais « Quelle représentation des données répond aux besoins avec le minimum de complexité nécessaire ? ». Conserver JSON ou le format existant est une décision valide si les exigences sont satisfaites. Aucun résultat de performance n'est présumé dans ce document.
