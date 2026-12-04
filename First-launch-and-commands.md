**English** · [Français](First-launch-and-commands-fr)

# First launch and commands

## First launch

1. Launch the app (`npm run app` from `app/`, or "Grand Sage.app"). An icon appears in the menu bar.
2. Allow the microphone when macOS asks.
3. The first-launch screens walk you through:
   - a short introduction, which you can skip;
   - a voice check: the VOICEVOX engine and your RVC model (see [Voice setup](Voice-setup));
   - your name, optional, with its pronunciation in katakana if you want, and whether the Sage may say it out loud. Your name stays on this Mac;
   - the provider: Claude or Codex (the local AI is marked "soon"). See [Providers](Providers);
   - the interface language;
   - a recovery phrase for your encrypted data, shown once. Note it somewhere safe (see [Privacy and security](Privacy-and-security)).

The first launch also gives the Sage its first skills (see [Skills and growth](Skills-and-growth)). "Replay the intro" in the ring menu shows the introduction again.

## Waking the Sage

- Say "Great Sage" then your request, or "Great Sage" alone then the request. "Grand Sage" works too, in either language.
- The shortcut `Ctrl/Cmd+Shift+Space` (`app.hotkey`) wakes the Sage without speaking.
- To type: click the orb, write the request, confirm.

## Spoken commands

Voice commands are understood in French and in English, whatever the interface language. A mode word or a switch phrase counts only when it is the whole command; "teach me recursion" stays an ordinary request.

| Say (English) | French | What it does |
|---|---|---|
| "Great Sage", then a request | « Grand Sage », puis une demande | Runs the request. |
| "yes" / "no" | « oui » / « non » | Answers a confirmation. Any negation counts as no. |
| "yes to all" | « oui pour tout » | Accepts the rest of the task. |
| "Great Sage, stop" (or "cancel") | « Grand Sage, stop » (or « arrête », « halte ») | Stops the task. Esc works too. |
| "Great Sage, menu" | « Grand Sage, menu » | Opens the ring menu. |
| "mute" / "mute mode" | « tais-toi » / « mode muet » | Mute mode, without stopping the current task. |
| "you can speak" / "unmute" | « tu peux parler » / « mode voix » | Leaves mute mode. |
| "teach me" / "learning mode" | « apprends-moi » / « mode apprendre » | [Learn mode](Learn-mode). |
| "direct mode" | « mode direct » | Back to direct answers. |
| "use Claude" / "use Codex" | « utilise Claude » / « utilise Codex » | Switches the provider. |
| "open YouTube" | « ouvre YouTube » | Opens a named shortcut (see below). |
| "enable free search" / "disable free search" | « active la recherche libre » / « coupe la recherche libre » | A trust switch, once its skill is owned. See [Trust and routines](Trust-and-routines). |
| "turn on the coach" / "turn off the coach" | « active le coach » / « désactive le coach » | The [League of Legends coach](League-of-Legends-coach). |

Routines and learn mode have their own phrases: see [Trust and routines](Trust-and-routines) and [Learn mode](Learn-mode).

## The ring menu

Say "Great Sage, menu" or click. Then say an entry's name or click it. "back" returns to the main page; "stop", "cancel" or "close" closes the menu.

| Entry | What it does |
|---|---|
| Growth | The Growth window: rank, skills, work time. |
| Confirmations | Confirmation mode: Always ask, Risky actions, Automatic. |
| Memory | The Memory window: what the Sage remembers, and « Forget everything ». |
| Improvement | The Improvement window (see [Skills and growth](Skills-and-growth)). |
| Replay the intro | Shows the first-launch introduction again. |
| Export my data | Writes your data to one JSON file, after you confirm. |
| Reload / Update | Restarts the Sage / updates it. |
| Theme | Switches to the next colour theme you own. |
| Mute mode | Same as saying "mute". |
| Coding help | Direct or Learn (see [Learn mode](Learn-mode)). |
| File reading: yes to all | Withdraws the learn-mode "Yes to all" for the current project. |
| Provider | Claude or Codex. |
| Language | Auto (system), French, English. |
| Agents | Connect Claude Code or Codex hooks (see [VS Code extension](VS-Code-extension)). |
| Voice | Speed and intonation. Shown once the "Chosen Voice" skill is owned. |
| Trust | The trust switches. Shown once one of their skills is owned. |
| League coach | The coach's switches. |

The menu bar menu (the Sage icon) also holds the confirmation mode, the League coach submenu and Debug > Log voix (voice log).

## Confirmation mode

Three modes: **Always ask** (the default), **Risky actions** only, **Automatic**. Choose it in the ring menu (Confirmations) or in the menu bar menu. Dangerous commands, sensitive files, paths outside the project and the app's private files are always asked or refused.

## Named shortcuts

`app.raccourcis` in `settings.json` maps a name to `https://…` or to `app:<Name>`:

```json
"raccourcis": {
  "YouTube": "https://www.youtube.com",
  "Discord": "app:Discord"
}
```

Then say "open YouTube" or "launch Discord".

## Interface language

- Two languages: French and American English. The setting is `app.language` in `settings.json`: `auto` (default: English if the system is English, French otherwise), `fr` or `en`.
- Choose it at first launch, or later: "Great Sage, menu", then "language". The page offers automatic, French and English. The choice applies live, including Whisper's listening language.
- The character is named "Great Sage" in English and "Grand Sage" in French. The wake word accepts both in either language.
- A wrong choice can always be undone by voice, since both languages are understood.
- The prompts sent to the provider follow the interface language.
- The spoken voice stays Japanese in both languages.
