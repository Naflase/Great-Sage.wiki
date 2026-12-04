**English** · [Français](Providers-fr)

# Providers: Claude or Codex

The Sage does not think by itself. It hands each request to a provider:

| Provider | Value | Status |
|---|---|---|
| Claude, through Claude Code | `claude` | The default. Full flow: analysis and changes. |
| Codex, OpenAI's CLI | `codex` | Read-only analysis in this release. |
| Local AI | `local` | **Coming soon.** Reserved; it cannot be selected yet. |

## Choose a provider

- On the first-launch screen. Existing installations see it once.
- From the "Provider" entry of the ring menu.
- By voice: "Great Sage, use Claude" or "use Codex" (« utilise Claude » / « utilise Codex »).

The choice is stored in `settings.json` → `brain.provider`.

## Sign in

The first-launch screen shows whether each provider is found and signed in. If not:

```sh
claude auth login    # Claude Code
codex login          # Codex
```

If Codex is not installed or not signed in when you make a request, the task fails with a message suggesting you switch back to Claude.

## Claude

- Uses the Claude Agent SDK with your Claude Code login.
- Follows the Sage's policy: confirmations, protected files, the [trust switches](Trust-and-routines).
- Tasks that improve the Sage itself always use Claude.

## Codex

- Read-only analysis only: Codex does not make changes in this release.
- Every command Codex runs stays inside its macOS sandbox, under a permission profile the Sage sets for each task. Those commands can read the project folder and the parts of macOS every account can read. They cannot read your home folder or the shared temporary folders, and they have no network.
- Before every Codex task, the Sage runs a local check of that sandbox. If anything fails, Codex is not started.
- Many Codex features are switched off for Sage tasks (plugins, MCP servers, hooks, web search, sub-agents and more).
- Codex tasks have no maximum duration; only "stop" ends one. Codex sessions cannot be resumed.

**What Codex sends to OpenAI.** Your request, the Sage instructions placed before it (your remembered preferences, the tone, memory excerpts), and the contents of every file Codex reads in the project folder, **secrets included**. Only the Sage's own private data is hidden from Codex. Codex also reads its own settings in `~/.codex`, which can change things the sandbox does not cover.

These guarantees were verified with Codex 0.166.0. Read the full list of limits in [docs/PRIVACY.md, section 3](https://github.com/Naflase/Great-Sage/blob/main/docs/PRIVACY.md#3-what-leaves-your-machine-and-to-whom) before you use Codex on a project with secrets.

## Local AI

A local provider, where everything stays on your Mac, is planned. Today, only Claude and Codex can be chosen.
