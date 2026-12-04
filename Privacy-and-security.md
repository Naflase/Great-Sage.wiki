**English** · [Français](Privacy-and-security-fr)

# Privacy and security

This page is a summary. The full text, with the data inventory, retention and GDPR rights, is [docs/PRIVACY.md](https://github.com/Naflase/Great-Sage/blob/main/docs/PRIVACY.md). The vulnerability policy is [SECURITY.md](https://github.com/Naflase/Great-Sage/blob/main/SECURITY.md).

## In short

- The Sage is a local macOS app. There is no project server: the author receives nothing.
- No analytics, no telemetry.
- Memory, growth, journal and work time stay on your Mac, in `data/`, which git ignores.
- The voice and speech recognition run locally.

## What leaves your Mac

| Destination | What | When |
|---|---|---|
| Anthropic, through Claude Code | Your requests and the context a task needs | On every request, if you chose Claude |
| OpenAI, through Codex | Your request, the Sage instructions, and every file Codex reads in the project | On every request, if you chose Codex |
| Anthropic, web search tool | The city and the news topics (and the date) | Once in the morning, only after you said yes to weather or news |
| A private GitHub repository you configure | An encrypted backup | Only if you turn it on, at most once every 24 h |
| Hugging Face | Model downloads (Whisper, base RVC) | On first use |
| VOICEVOX | The engine download | When you install it |
| Anyone | Nothing from the League coach | Never |

Your name is not sent to Claude. See [Providers](Providers) for what Codex can read.

## Local services

- The voice service listens only on `127.0.0.1:8765`.
- Beats arrive on a local port protected by a token. The token file has mode 0600.

## Encryption at rest

- The personal data files (memory, journal, work time, suggestions, your name, progression, rituals, learning) are encrypted with AES-256-GCM.
- The data key is in the macOS Keychain.
- At first start, the Sage shows a **recovery phrase** once. You need it if the Keychain item is lost (new Mac, reinstall). The Sage itself never stores or logs it.

## Backup

Off until you configure it. If you turn it on, `data/*.json` is sent encrypted (AES-256-GCM, key in the macOS Keychain) to a private GitHub repository that you provide.

## Your controls

- **Export:** "Export my data" (ring menu or menu bar menu) writes one JSON file, after you confirm. It is in clear text: protect it.
- **Forget:** « Forget everything » in the Memory window.
- **Full erasure:** delete `data/`, `~/Library/Application Support/Grand Sage/` and your backup repository.
- **Confirmation mode:** the Sage asks before acting, according to this setting (see [First launch and commands](First-launch-and-commands)).
- **Beats:** per-project consent and a global pause in the [VS Code extension](VS-Code-extension).

## Never publish

- Your `data/` folder.
- Your `.pth` / `.index` voice models.
- Your backup.

## Report a problem

- A vulnerability: report it privately with GitHub private vulnerability reporting (the repository's **Security** tab, then **Report a vulnerability**). Do not open a public issue for it. See [SECURITY.md](https://github.com/Naflase/Great-Sage/blob/main/SECURITY.md).
- Any other problem: the repository's issue tracker. Do not post personal data, tokens or backup contents there.
