**English** · [Français](Installation-fr)

# Installation

## Requirements

- macOS on Apple Silicon. The runtime uses `mlx-whisper` and the `mps` GPU.
- A recent Node.js and npm. The project was developed with Node 25.
- Python 3.10. This is the version of `runtime/rvc-venv` (Python 3.10.19, created with `uv`).
- `ffmpeg` in the PATH (voice effect, Kyoko fallback).
- A provider:
  - Claude Code installed and signed in to your account. The brain uses the Claude Agent SDK with your login.
  - Or OpenAI's Codex CLI, installed and signed in.
- Microphone permission for the app. macOS asks on first launch.
- Optional: Visual Studio Code, Cursor or VSCodium, for the work-time beats.

## 1. Get the code

```sh
git clone https://github.com/Naflase/Great-Sage.git
cd Great-Sage
```

All the commands below start from the repository root.

## 2. Install the app

```sh
cd app
npm ci
npm test            # quick check, optional
```

## 3. Create the Python environment

The voice service runs in `runtime/rvc-venv`. Go back to the repository root first (`cd ..`).

> **To be verified.** The creation command is not in the repository, only the dependency installation.

```sh
uv venv --python 3.10 runtime/rvc-venv
VIRTUAL_ENV=$PWD/runtime/rvc-venv uv pip install -r voice/requirements.txt
```

The app finds this Python through the `app.python` key in `settings.json` (`runtime/rvc-venv/bin/python` by default).

## 4. Add a voice

Download the VOICEVOX engine and, if you want, add an RVC model. Follow [Voice setup](Voice-setup). Without VOICEVOX, the Sage falls back to the built-in macOS voice Kyoko.

## 5. Sign in to your provider

The first-launch screen checks your provider and shows a hint if you are not signed in:

```sh
claude auth login    # Claude Code
codex login          # Codex
```

See [Providers](Providers).

## 6. Launch

Run the app from source (builds, then opens Electron):

```sh
cd app
npm run app
```

Demo variant without a real voice or brain:

```sh
npm run app:fake
```

Install "Grand Sage.app" in `/Applications`:

```sh
npm run package
```

The package contains only the interface and the brain. The voice runtime, `settings.json` and `data/` stay in the project folder, so keep that folder.

An icon appears in the menu bar. Allow the microphone when macOS asks. Then read [First launch and commands](First-launch-and-commands).

## Other scripts

From `app/`:

| Command | What it does |
|---|---|
| `npm run build` | Builds the app into `dist/`. |
| `npm run typecheck` | Checks the TypeScript types. |
| `npm run brain -- "<request>"` | Runs the brain from the command line. |

The League coach scripts (`npm run coach:*`) are listed on [League of Legends coach](League-of-Legends-coach). The test commands are on [Development](Development).
