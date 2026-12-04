**English** · [Français](FAQ-and-troubleshooting-fr)

# FAQ and troubleshooting

## General

**Does the repository include a voice?**
No. It ships no voice, no model and no third-party audio. You supply a VOICEVOX speaker and, if you want, an RVC model. See [Voice setup](Voice-setup).

**Can I use it without Claude?**
Yes, with Codex, in read-only analysis. A local AI provider is coming soon but cannot be selected yet. See [Providers](Providers).

**Can I try it without installing a voice or a provider?**
Yes: `npm run app:fake` from `app/` runs a demo without a real voice or brain.

**Does it work on Intel Macs, Windows or Linux?**
It needs macOS on Apple Silicon: the runtime uses `mlx-whisper` and the `mps` GPU.

**Is it in English?**
The interface is in French and American English. The spoken voice stays Japanese in both. See [First launch and commands](First-launch-and-commands#interface-language).

**Where is my data?**
In `data/` in the project folder, and in `~/Library/Application Support/Grand Sage/`. See [Privacy and security](Privacy-and-security).

**Does the installed app still need the project folder?**
Yes. The package contains only the interface and the brain. The voice runtime, `settings.json` and `data/` stay in the project folder.

## Voice and listening

**Nothing is heard.**
Run `runtime/rvc-venv/bin/python -m voice --say "告。成功しました。"` from the repository root. Read `voice` and `warnings` in the output. Check the output volume.

**The voice is the macOS voice (Kyoko).**
The VOICEVOX engine is missing or does not start. Check that `runtime/voicevox_engine/run` exists and is executable.

**My RVC model is not used.**
Check that a `.pth` is in `voices/rvc/`, that `use_rvc` is `true` in `settings.json`, and read `warnings`.

**The Sage does not hear me.**
Allow the microphone for the app (System Settings > Privacy > Microphone). The keyboard shortcut `Ctrl/Cmd+Shift+Space` still works, and you can click the orb to type.

**The Sage mishears its name.**
Add the mishearings to `voice_service.listen.wake_variants` in `settings.json`.

**It crashes when loading RVC.**
Keep `KMP_DUPLICATE_LIB_OK=TRUE` and `OMP_NUM_THREADS=1`, which the project sets.

**The Sage is silent but works.**
It may be in mute mode. Say "you can speak" (« tu peux parler »).

## Providers

**Claude is "found, not signed in".**
Run `claude auth login` in a terminal.

**A Codex task fails at once.**
Codex may be missing or signed out: run `codex login`. If the Sage cannot verify Codex's sandbox, Codex is not started and the message suggests updating Codex or switching to Claude. A project folder that contains your home folder or a temporary folder, or whose path contains `"`, `\`, `*`, `?`, `[`, `]`, `{` or `}`, is refused.

## Data and keys

**I moved to a new Mac and the Sage asks for a phrase.**
The Keychain item holding your data key is missing. Enter the recovery phrase shown at first start. Closing that window quits without touching any data.

**How do I erase everything?**
« Forget everything » in the Memory window forgets the memory and learned preferences. For a complete erasure, delete `data/`, `~/Library/Application Support/Grand Sage/` and your backup repository on GitHub.

## League coach

**The coach shows nothing.**
League must run in borderless or windowed mode, not exclusive fullscreen. Also check the coach is on, and not hidden ("Great Sage, show").

**Champion select shows no plan.**
Expected: the match table shipped today is empty. See [League of Legends coach](League-of-Legends-coach).

**Where are player profiles and the win percentage?**
Player profiles are withdrawn from the public app. The win percentage needs a trained model that is not shipped yet. See [League of Legends coach](League-of-Legends-coach).

## Still stuck?

Open an issue on the repository. Do not post personal data, tokens or backup contents. For a vulnerability, follow [SECURITY.md](https://github.com/Naflase/Great-Sage/blob/main/SECURITY.md).
