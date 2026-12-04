**English** · [Français](Learn-mode-fr)

# Learn mode

In learn mode, the Sage explains code instead of writing it for you. It builds a roadmap for a project, proposes steps you write yourself, and plays short animated explanations. It works with the [VS Code extension](VS-Code-extension).

## Turn it on or off

- Say "Great Sage, teach me" or "learning mode" (« apprends-moi », « mode apprendre »).
- Say "direct mode" (« mode direct ») to go back to direct answers.
- Or use "Coding help" in the ring menu: Direct or Learn.
- On a new project, the Sage may offer learn mode. Answer OK, "Not for this project", "Direct mode" or "Later".

## The roadmap

1. The Sage asks what you want to build, then confirms your goal.
2. It proposes a roadmap of 4 to 8 steps. Each step is something **you** write: a title, a duration and at most 3 files. No code is given.
3. You can edit it, add a step, reorder it, then say "looks good".

To build the roadmap, the Sage reads a file only when you list it in `apprentissage.fichiersFeuille`, or when it asks and you answer Yes, Yes to all, or No. "Yes to all" applies only to that project. Sensitive files stay refused even then.

## Explanations

In the VS Code JavaScript/TypeScript context menu, **▶ Explain with the Sage** opens the animated panel. The commands `grandSage.explain` (the current symbol) and `grandSage.explainAt` (the function under the cursor) do the same.

Claude receives only the project name and the explained extract, 10 to 25 lines. Never a whole file or project. Lines that look like secrets are masked.

## Spoken commands

| Say | French | What it does |
|---|---|---|
| "explain this" | « explique ça » | Explains the current code. |
| "start" | « lance » | Starts the step's animation. |
| "replay" / "slower" / "skip" | « rejoue » / « ralentis » / « passe » | Controls the animation. |
| "understood" / "review later" | « compris » / « à revoir » | Marks the notion. |
| "more details" / "show me the code" | « plus de détails » / « montre le code » | More help. |
| "zoom in" / "go up" / "show the map" / "show the route" | « zoome » / « remonte » / « montre la carte » / « montre le trajet » | Changes the zoom. |
| "beginner level" / "intermediate level" | « niveau débutant » / « niveau intermédiaire » | Sets the explanation level. |
| "my roadmap" / "what I know" | « ma feuille de route » / « ce que je sais » | Shows the roadmap or what you know. |
| "add a step: …" | « ajoute une étape : … » | Adds a roadmap step. |
| "later" / "I know this" / "not for this project" | « plus tard » / « je connais » / « pas pour ce projet » | Answers a proposal. |
| "pause for an hour" | « pause une heure » | No suggestions for an hour. |
| "run the tests without asking for this project" | « lance les tests sans demander pour ce projet » | Runs this project's tests without asking again. |
| "ask before running tests" | « demande avant les tests » | Asks again before tests. |
| "ask before reading my files" | « demande avant de lire mes fichiers » | Withdraws "Yes to all". |

The ring menu entry "File reading: yes to all" also withdraws it for the current project.

## Tests and review

- Project tests run only after your confirmation, or automatically for projects in `apprentissage.testsAuto`. They run in the editor's visible terminal.
- The Sage remembers the notions to review and may offer a short review the next day.

## Settings

In `settings.json`, block `apprentissage`:

| Key | Meaning | Default |
|---|---|---|
| `auto` | Automatic proposals | `true` |
| `niveau` | `debutant` or `intermediaire` | `debutant` |
| `fichiersFeuille` | File patterns the roadmap may read without asking | empty |
| `testsAuto` | Projects whose tests run without asking again | empty |

The pause blocks automatic proposals and step checks; explicit explain commands stay available.

Learning data (`apprentissage.json`, `explications.json`, `progression.json`) is encrypted, exported and backed up. With Codex, learn mode does not save notions. See [Privacy and security](Privacy-and-security).
