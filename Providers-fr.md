[English](Providers) · **Français**

# Fournisseurs : Claude ou Codex

Le Sage ne réfléchit pas tout seul. Il confie chaque demande à un fournisseur :

| Fournisseur | Valeur | État |
|---|---|---|
| Claude, via Claude Code | `claude` | Par défaut. Flux complet : analyse et modifications. |
| Codex, la CLI d'OpenAI | `codex` | Analyse en lecture seule dans cette version. |
| IA locale | `local` | **Bientôt.** Réservée ; elle ne peut pas encore être choisie. |

## Choisir un fournisseur

- Sur l'écran du premier lancement. Les installations existantes le voient une fois.
- Depuis l'entrée « Fournisseur » du menu en anneau.
- À la voix : « Grand Sage, utilise Claude » ou « utilise Codex » ("use Claude" / "use Codex").

Le choix est enregistré dans `settings.json` → `brain.provider`.

## Se connecter

L'écran du premier lancement indique si chaque fournisseur est trouvé et connecté. Sinon :

```sh
claude auth login    # Claude Code
codex login          # Codex
```

Si Codex n'est pas installé ou pas connecté au moment d'une demande, la tâche échoue avec un message qui propose de repasser à Claude.

## Claude

- Utilise le Claude Agent SDK avec ta connexion Claude Code.
- Suit la politique du Sage : confirmations, fichiers protégés, [interrupteurs de confiance](Trust-and-routines-fr).
- Les tâches qui améliorent le Sage lui-même passent toujours par Claude.

## Codex

- Analyse en lecture seule : Codex ne fait pas de modifications dans cette version.
- Chaque commande lancée par Codex reste dans son bac à sable macOS, sous un profil de permissions que le Sage fixe pour chaque tâche. Ces commandes peuvent lire le dossier du projet et les parties de macOS lisibles par tous les comptes. Elles ne peuvent lire ni ton dossier personnel ni les dossiers temporaires partagés, et n'ont pas de réseau.
- Avant chaque tâche Codex, le Sage vérifie ce bac à sable en local. Au moindre échec, Codex n'est pas lancé.
- Beaucoup de fonctions de Codex sont coupées pour les tâches du Sage (plugins, serveurs MCP, crochets, recherche web, sous-agents, etc.).
- Les tâches Codex n'ont pas de durée maximale ; seul « stop » en arrête une. Les sessions Codex ne sont pas reprises.

**Ce que Codex envoie à OpenAI.** Ta demande, les consignes du Sage placées avant (tes préférences retenues, le ton, des extraits de mémoire) et le contenu de chaque fichier que Codex lit dans le dossier du projet, **secrets compris**. Seules les données privées du Sage sont cachées à Codex. Codex lit aussi ses propres réglages dans `~/.codex`, qui peuvent changer des choses que le bac à sable ne couvre pas.

Ces garanties ont été vérifiées avec Codex 0.166.0. Lis la liste complète des limites dans [docs/PRIVACY.fr.md, section 3](https://github.com/Naflase/Great-Sage/blob/main/docs/PRIVACY.fr.md#3-ce-qui-sort-de-ta-machine-et-vers-qui) avant d'utiliser Codex sur un projet qui contient des secrets.

## IA locale

Un fournisseur local, où tout reste sur ton Mac, est prévu. Aujourd'hui, seuls Claude et Codex peuvent être choisis.
