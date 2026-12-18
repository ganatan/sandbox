# 048 — Préparer son environnement IA avec OpenCode, les Skills et Qdrant

18 décembre 2026 · [Document précédent](047-kafka-consumer-groups-partitions-offsets.md)

## 1. Que préparer avant de connaître le projet ?

Le premier jour, on doit pouvoir ouvrir un dépôt inconnu, trouver comment le lancer et suivre une fonctionnalité du point d’entrée jusqu’au test. Le premier livrable sera une carte du projet dont chaque affirmation peut être vérifiée dans le code.

Commencer avec Git, OpenCode et les trois modèles disponibles. Reporter le choix d’un moteur de recherche jusqu’au premier test sur de vrais dépôts.

| Élément | Rôle | Exemple |
|---|---|---|
| LLM | Raisonne sur les informations reçues | Expliquer un flux |
| Agent | Associe un rôle, un modèle et des permissions | Explorer en lecture seule |
| AGENTS.md | Donne des consignes permanentes | Citer les sources |
| Skill | Décrit une procédure réutilisable | Découvrir un dépôt |
| Commande | Déclenche une procédure | `/discover` |
| CLI ou MCP | Donne accès à des outils | Chercher un fichier dans GitLab |
| RAG | Recherche des extraits et les fournit au modèle | Retrouver une décision dans plusieurs dépôts |
| Qdrant | Stocke et recherche des vecteurs avec leurs métadonnées | Retrouver des passages de sens proche |

## 2. Créer un dépôt personnel

Dans un répertoire de travail, utiliser PowerShell ou Bash.

```sh
git --version
opencode --version
mkdir ai-workspace
cd ai-workspace
git init
mkdir skills
mkdir skills/discover-project
mkdir commands
mkdir benchmarks
```

Conserver dans ce dépôt les procédures génériques, les modèles de documents et les tests sur données fictives. Garder les rapports de mission, le code privé et les index dans l’environnement autorisé du projet. Conserver les identifiants hors de Git.

## 3. Écrire les consignes communes

Créer `AGENTS.md` à la racine de `ai-workspace`.

```markdown
# Règles de travail

- Répondre en français.
- Lire les consignes et les conventions du dépôt.
- Distinguer les faits vérifiés, les hypothèses et les inconnues.
- Citer les fichiers qui justifient les conclusions.
- Limiter les modifications à la demande.
- Après modification, vérifier le diff et exécuter les tests pertinents.
- Indiquer les tests exécutés, leurs résultats et les contrôles manquants.
```

Placer les versions, les commandes de compilation et les particularités d’une application dans ses consignes locales. Vérifier les permissions effectives des agents et des outils. Les consignes écrites seules ne garantissent pas la lecture seule.

## 4. Créer le premier Skill

Créer `skills/discover-project/SKILL.md`.

```markdown
---
name: discover-project
description: Analyser un dépôt inconnu et produire une fiche de démarrage vérifiable.
---

1. Lire les consignes, le README, les manifestes et la configuration CI.
2. Repérer les applications, les points d’entrée et les tests.
3. Suivre un cas d’usage du point d’entrée jusqu’au résultat observable.
4. Relever les commandes de lancement, de compilation et de test.
5. Pour chaque commande, préciser le répertoire et les prérequis.
6. Signaler les contradictions entre documentation, code et CI.
7. Si le dépôt est vide, décrire les informations manquantes et s’arrêter.

Présenter un résumé, un tableau composant / rôle / fichier et les commandes.
Citer les chemins et les symboles. Distinguer commande trouvée et commande exécutée.
Ne modifier aucun fichier. Ne lancer aucun script du dépôt.
```

Créer ensuite `commands/discover.md`.

```markdown
Charge le skill discover-project et applique-le au dépôt courant.
Si le skill est indisponible, signale-le.
Périmètre facultatif demandé par l’utilisateur : $ARGUMENTS
```

## 5. Rendre la commande disponible dans les autres projets

OpenCode ne charge pas automatiquement les fichiers d’un dépôt personnel situé à côté du projet. Pour un usage global, déployer les fichiers selon cette correspondance.

| Source dans ai-workspace | Destination utilisateur |
|---|---|
| `AGENTS.md` | `~/.config/opencode/AGENTS.md` |
| `skills/discover-project/SKILL.md` | `~/.config/opencode/skills/discover-project/SKILL.md` |
| `commands/discover.md` | `~/.config/opencode/commands/discover.md` |

Exemple PowerShell à exécuter depuis `ai-workspace`. Il conserve les fichiers existants et signale les différences à fusionner.

```powershell
$root = Join-Path $HOME ".config/opencode"
$files = @("AGENTS.md", "skills/discover-project/SKILL.md", "commands/discover.md")
foreach ($file in $files) {
    $target = Join-Path $root $file
    New-Item -ItemType Directory -Force -Path (Split-Path $target) | Out-Null
    if (Test-Path -LiteralPath $target) {
        git diff --no-index -- $target $file
    } else {
        Copy-Item -LiteralPath $file -Destination $target
    }
}
```

Pour limiter l’essai à un projet, placer le Skill sous `.opencode/skills/`, la commande sous `.opencode/commands/` et les consignes à la racine du dépôt de test.

## 6. Vérifier le fonctionnement

Ouvrir une nouvelle session OpenCode depuis un dépôt de test connu. Relever `git status --short` avant et après l’essai.

```text
/discover
/discover Suivre le parcours d’une recherche depuis sa saisie jusqu’au résultat.
```

Vérifier que le Skill a été chargé, que les symboles cités existent et que les commandes correspondent à la CI. Le statut Git doit rester identique. Sur un dépôt vide, vérifier que le modèle signale l’absence de code sans inventer de framework.

## 7. Comparer les trois modèles

Utiliser le même commit, les mêmes outils et une session neuve par essai. Préparer les réponses attendues avant de comparer les modèles. Pour la correction, utiliser une copie de travail isolée par modèle.

| Épreuve | Mesure | LLM 1 | LLM 2 | LLM 3 |
|---|---|---|---|---|
| Découverte | Faits exacts sur 10 | — | — | — |
| Correction d’un défaut connu | Tests réussis sur le total | — | — | — |
| Revue d’un diff préparé | Défauts trouvés et fausses alertes | — | — | — |
| Coût de travail | Durée jusqu’à validation, corrections humaines incluses | — | — | — |

Réserver le rôle d’explorateur au modèle qui cite les meilleures preuves. Pour le développement, choisir celui qui produit une correction validée le plus vite. Pour la revue, privilégier la détection des régressions avec peu de fausses alertes. Un modèle peut remplir plusieurs rôles.

## 8. Organiser la mémoire du projet

Le travail de sélection des informations fournies au modèle s’appelle le *context engineering*. Pour chaque tâche, fournir l’objectif, les règles applicables, les extraits utiles et le critère de réussite.

- **Session** — hypothèse en cours, erreur observée et résultats des essais.
- **Markdown versionné dans le projet** — commandes validées, carte des composants et décisions datées.
- **Index de recherche** — fragments retrouvables avec dépôt, chemin, symbole et commit.

Pour reprendre le lendemain, consigner ce qui fonctionne, le test qui échoue encore et la prochaine vérification. Vérifier le commit avant de réutiliser cette note.

## 9. Choisir le moteur de recherche

| Question | Premier outil à essayer |
|---|---|
| Où est appelé un symbole précis ? | Références de l’IDE, puis `git grep` ou `rg` |
| Quels dépôts utilisent une dépendance ? | Recherche GitLab et lecture des manifestes |
| Quels documents contiennent ces termes ? | Recherche plein texte, éventuellement SQLite FTS5 |
| Où traite-t-on deux fois la même demande, quel que soit le vocabulaire ? | Recherche sémantique ou hybride |
| Une base PostgreSQL existe déjà et le besoin vectoriel est limité | Évaluer pgvector |
| Plusieurs projets nécessitent un index vectoriel dédié | Évaluer Qdrant |

Exemple de première recherche dans les fichiers suivis par Git.

```sh
git grep -n -i -E 'idempoten|dedup|duplicate|doublon'
```

Examiner aussi les contraintes d’unicité et les tests de rejeu. Si une application appelle ce mécanisme « réservation de clé », la recherche par mots-clés peut manquer le bon passage.

## 10. Mesurer l’intérêt de Qdrant

Préparer dix questions représentatives et identifier manuellement les fichiers attendus. Tester la recherche textuelle, puis la recherche hybride sur le même état du code. Pour chaque question, relever la présence d’un fichier pertinent parmi les cinq premiers résultats, le temps jusqu’à la réponse vérifiée et les affirmations sans preuve.

Retenir Qdrant si le gain sur les recherches difficiles justifie l’indexation, la maintenance et la gestion des accès. Si les recherches locales suffisent, conserver le dispositif simple.

### Architecture d’un pilote RAG

```mermaid
flowchart TD
    G[Dépôts autorisés] --> D[Découpage par symbole ou section]
    D --> E[Modèle d'embeddings]
    E --> Q[Qdrant]
    U[Question] --> V[Encodage de la question]
    V --> R[Recherche filtrée]
    Q --> R
    R --> S[Vérification dans Git]
    S --> O[Réponse OpenCode avec sources]
```

1. Sélectionner un dépôt pilote et exclure secrets, dépendances téléchargées et fichiers générés inutiles.
2. Découper par fonction, type ou section documentaire. Associer dépôt, chemin, commit, symbole et version du modèle à chaque fragment.
3. Encoder documents et requêtes avec un modèle compatible. Dimensionner la collection selon les vecteurs produits.
4. Appliquer les droits de lecture avant de transmettre les extraits au LLM. Tester aussi le cas d’un utilisateur sans accès.
5. Vérifier les passages retrouvés dans la révision Git ciblée, notamment si la branche locale a changé.
6. Après fusion, réindexer les changements et retirer les fragments supprimés ou renommés. Répercuter les révocations d’accès.

## 11. Routine quotidienne

1. **Découvrir** — lancer `/discover` sur un dépôt inconnu.
2. **Cadrer** — décrire le comportement attendu et un test d’acceptation.
3. **Modifier** — travailler sur un changement limité et reproductible.
4. **Vérifier** — lancer les tests, lire le diff et demander une revue indépendante si le risque le justifie.
5. **Capitaliser** — conserver la décision dans le projet et améliorer le Skill si la méthode est réutilisable.

Ajouter une intégration GitLab, Nexus ou MCP lorsqu’une étape manuelle se répète. Mesurer le temps gagné sur la tâche complète, jusqu’au résultat validé.

## Références

- [OpenCode — Instructions](https://opencode.ai/docs/instructions/)
- [OpenCode — Skills](https://opencode.ai/docs/skills/)
- [OpenCode — Commandes](https://opencode.ai/docs/commands/)
- [OpenCode — Permissions](https://opencode.ai/docs/permissions/)
- [Agent Skills — Format ouvert](https://agentskills.io/home)
- [Qdrant — Recherche vectorielle](https://qdrant.tech/documentation/overview/)
