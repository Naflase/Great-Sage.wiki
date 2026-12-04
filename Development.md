**English** · [Français](Development-fr)

# Development

Read [CONTRIBUTING.md](https://github.com/Naflase/Great-Sage/blob/main/CONTRIBUTING.md) first. This page sums up the commands.

## Layout

| Folder | What it holds |
|---|---|
| `app/` | The Electron app: `core/` (orchestrator, skills, memory…), `brain/` (Claude and Codex), `electron/` (main process), `ui/`, `e2e/` |
| `voice/` | The Python voice service (VOICEVOX, RVC, Whisper). Protocol in `voice/README.md` |
| `editors/vscode/` | The VS Code extension |
| `docs/` | Privacy, agents, plans and specifications |
| `prototypes/sage-screens/` | Screen prototypes |

## Scripts

From `app/`:

```sh
npm ci
npm run build        # build into dist/
npm run typecheck    # TypeScript types
npm test             # vitest
npm run app          # build and run
npm run app:fake     # build and run with a fake voice and brain (SAGE_FAKE=1)
npm run brain -- "<request>"   # the brain alone, from the command line
```

## Tests

```sh
(cd app && npm test && npm run typecheck)         # TypeScript (vitest)
(cd editors/vscode && npm test)                    # the extension
runtime/rvc-venv/bin/python -m pytest              # voice service, mocked components
KMP_DUPLICATE_LIB_OK=TRUE OMP_NUM_THREADS=1 \
  runtime/rvc-venv/bin/python -m pytest -m integration   # real VOICEVOX / RVC / Whisper
```

Run these from the repository root. Every behaviour change comes with tests, and `npm run typecheck` and `npx vitest run` must pass.

### Opt-in runs

From `app/`:

| Variable | What it runs |
|---|---|
| `RUN_E2E=1` | The end-to-end tests in `app/e2e/`. Not run in CI. |
| `RUN_FLASH=1` | The flash meter: `RUN_FLASH=1 npx vitest run e2e/flashMeter.test.ts` |
| `RUN_CLAUDE=1` | A test against the real Claude Code (uses your subscription quota): `RUN_CLAUDE=1 npx vitest run brain/tests/real.test.ts` |

### Hidden end-to-end runs

The e2e tests launch the real Electron app in fake mode, with no voice and no Claude. They never take your screen:

- The helper `app/e2e/resources.ts` (`fakeEnv` and `resources.launch`) starts the app with `SAGE_FAKE=1` and `SAGE_E2E_QUIET=1`.
- With both variables, windows are created hidden and are never shown or focused (`app/electron/quietMode.ts`).
- Each test gets its own temporary data files and a test-only data key.

```sh
cd app
npm run build
RUN_E2E=1 npx vitest run e2e/smoke.test.ts
```

Launch new e2e tests through the same helper. Some e2e tests ask you to close the running Sage first, because the app allows a single instance.

## Commits

Use `type(scope): description`.

- Types: `feat`, `fix`, `refactor`, `test`, `docs`, `ci`.
- Scopes: `voice`, `brain`, `orchestrator`, `ui`, `skills`, `memory`, `heartbeat`, `extension`, `electron`, `security`.
- Description: English, imperative, no final period.
- One logical change per commit.

## Rules

- Every displayed or spoken text goes into the language dictionaries (`app/core/locales/`, French and English). Do not hard-code it.
- Animations follow the limits in CONTRIBUTING.md, checked by `app/ui/tests/animationRules.test.ts`.
- Never commit `data/`, personal data, API keys, tokens, recovery phrases, voices or models.

## Optional tools

- graphify (`graphify-out/`) is an optional code-navigation tool. You do not need it to use or build the project.
- The prototypes in `prototypes/sage-screens/` ship no audio: `npm run dev`, `check` and `render` generate it first from your own voice setup (`gen_voice.py`). Layers that are not available are skipped with a message.
