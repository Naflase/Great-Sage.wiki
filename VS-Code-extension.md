**English** · [Français](VS-Code-extension-fr)

# VS Code extension and AI agents

The extension "Great Sage — heartbeats" sends the Sage work-time beats. They feed growth and language skills. It also carries [learn mode](Learn-mode) explanations. It works in VS Code, Cursor and VSCodium, and follows the editor's display language (English or French).

## Install

With the app running, build the package from the repository root:

```sh
cd editors/vscode
npm install && npm run package
```

Install it:

```sh
code --install-extension grand-sage-battements-0.1.0.vsix
```

`cursor` and `codium` work the same way.

## Consent and pause

1. On the first file of a project, the extension asks "Allow Great Sage to observe this project?". Without "Yes", nothing is sent.
2. Change the choice with the command "Great Sage: allow or refuse observation of this project".
3. "Great Sage: pause / resume observation" stops everything.
4. "Great Sage: read this project's dependencies (turn on / off)" is a separate, per-project option.

## What is sent

Only to `127.0.0.1`, with a local token:

- per beat: the time, the project, the relative file path, the language, the git branch, whether it was a write, and the editor;
- if you turn the option on: the names of dependencies (`package.json`, `pyproject.toml`, `requirements.txt`, `Cargo.toml`, `go.mod`).

Never the contents of files. Files ignored by git, secrets and protected files are excluded.

**Open project.** On startup, when the window regains focus and when the folder changes, the extension also sends the open folder's path and the editor's name (`POST /projet`), nothing else. This applies to any open project, even without per-project consent, but never while the global pause is on. The Sage uses it to pick your project back up (tasks, `TODO`, commits), read-only and locally. To exclude a project, list it in `rituels.projetsExclus` in `settings.json`.

## AI agents

Claude Code and Codex can count their work too.

1. Ring menu → "Agents" → "Claude Code" or "Codex".
2. The Sage shows the exact change to `~/.claude/settings.json` (Claude Code) or `~/.codex/hooks.json` (Codex), then writes it.
3. A copy of the original file is kept in `~/Library/Application Support/Grand Sage/agents-backups/` when the Sage can make one.

- Their time shows as "incl. agents" in the Code tab of the Growth window.
- Git-ignored files send nothing.
- "Pause agents" sends and records nothing, but keeps the hooks.
- "Disconnect" removes only the Sage's entries, and stops that agent's beats from being received, even from a session already running.
- File watching is a per-project fallback, off by default.

Other agents can send beats through the `grand-sage-beat` command or the local API. See [docs/agents.md](https://github.com/Naflase/Great-Sage/blob/main/docs/agents.md).

## Related

- [Learn mode](Learn-mode): explanations in the editor.
- [Privacy and security](Privacy-and-security): retention of beats.
