[English](Development) · **Français**

# Développement

Lis d'abord [CONTRIBUTING.fr.md](https://github.com/Naflase/Great-Sage/blob/main/CONTRIBUTING.fr.md). Cette page résume les commandes.

## Organisation

| Dossier | Ce qu'il contient |
|---|---|
| `app/` | L'application Electron : `core/` (orchestrateur, compétences, mémoire…), `brain/` (Claude et Codex), `electron/` (processus principal), `ui/`, `e2e/` |
| `voice/` | Le service voix en Python (VOICEVOX, RVC, Whisper). Protocole dans `voice/README.md` |
| `editors/vscode/` | L'extension VS Code |
| `docs/` | Confidentialité, agents, plans et spécifications |
| `prototypes/sage-screens/` | Prototypes d'écrans |

## Scripts

Depuis `app/` :

```sh
npm ci
npm run build        # compile dans dist/
npm run typecheck    # types TypeScript
npm test             # vitest
npm run app          # compile et lance
npm run app:fake     # compile et lance avec une fausse voix et un faux cerveau (SAGE_FAKE=1)
npm run brain -- "<demande>"   # le cerveau seul, en ligne de commande
```

## Tests

```sh
(cd app && npm test && npm run typecheck)         # TypeScript (vitest)
(cd editors/vscode && npm test)                    # l'extension
runtime/rvc-venv/bin/python -m pytest              # service voix, composants simulés
KMP_DUPLICATE_LIB_OK=TRUE OMP_NUM_THREADS=1 \
  runtime/rvc-venv/bin/python -m pytest -m integration   # vrais VOICEVOX / RVC / Whisper
```

Lance-les depuis la racine du dépôt. Chaque changement de comportement vient avec ses tests, et `npm run typecheck` et `npx vitest run` doivent passer.

### Exécutions à la demande

Depuis `app/` :

| Variable | Ce qu'elle lance |
|---|---|
| `RUN_E2E=1` | Les tests de bout en bout de `app/e2e/`. Ils ne tournent pas en CI. |
| `RUN_FLASH=1` | Le mesureur de flashs : `RUN_FLASH=1 npx vitest run e2e/flashMeter.test.ts` |
| `RUN_CLAUDE=1` | Un test contre le vrai Claude Code (consomme le quota de ton abonnement) : `RUN_CLAUDE=1 npx vitest run brain/tests/real.test.ts` |

### Tests de bout en bout cachés

Les tests e2e lancent la vraie application Electron en mode factice, sans voix ni Claude. Ils ne prennent jamais ton écran :

- L'aide `app/e2e/resources.ts` (`fakeEnv` et `resources.launch`) lance l'application avec `SAGE_FAKE=1` et `SAGE_E2E_QUIET=1`.
- Avec ces deux variables, les fenêtres sont créées cachées et ne sont jamais montrées ni mises au premier plan (`app/electron/quietMode.ts`).
- Chaque test a ses propres fichiers de données temporaires et une clé de données réservée aux tests.

```sh
cd app
npm run build
RUN_E2E=1 npx vitest run e2e/smoke.test.ts
```

Lance les nouveaux tests e2e par la même aide. Certains tests e2e demandent de fermer d'abord le Sage en cours, car l'application n'accepte qu'une seule instance.

## Commits

Utilise `type(scope): description`.

- Types : `feat`, `fix`, `refactor`, `test`, `docs`, `ci`.
- Portées : `voice`, `brain`, `orchestrator`, `ui`, `skills`, `memory`, `heartbeat`, `extension`, `electron`, `security`.
- Description : en anglais, à l'impératif, sans point final.
- Un changement logique par commit.

## Règles

- Tout texte affiché ou dit va dans les dictionnaires de langue (`app/core/locales/`, français et anglais). Ne l'écris pas en dur.
- Les animations respectent les limites de CONTRIBUTING.fr.md, vérifiées par `app/ui/tests/animationRules.test.ts`.
- Ne commite jamais `data/`, des données personnelles, des clés d'API, des jetons, des phrases de secours, des voix ou des modèles.

## Outils facultatifs

- graphify (`graphify-out/`) est un outil facultatif de navigation du code. Il n'est pas nécessaire pour utiliser ou construire le projet.
- Les prototypes de `prototypes/sage-screens/` ne livrent aucun audio : `npm run dev`, `check` et `render` le génèrent d'abord à partir de ta propre configuration de voix (`gen_voice.py`). Les couches indisponibles sont ignorées avec un message.
