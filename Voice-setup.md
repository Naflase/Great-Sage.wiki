**English** · [Français](Voice-setup-fr)

# Voice setup

The repository ships **no voice, no model and no third-party audio**. You supply your own and must respect the terms of each tool and voice you choose.

The Sage speaks Japanese, in both interface languages. The subtitles and the interface are translated.

## The three voice layers

Three layers exist, tried in this order:

1. **VOICEVOX + RVC.** The base VOICEVOX voice is converted with your RVC model. Reply `voicevox+rvc`.
2. **VOICEVOX alone.** Used if no RVC model is present, if `use_rvc` is `false`, or if the conversion fails. Reply `voicevox`.
3. **Kyoko.** The built-in Japanese macOS voice (`say -v Kyoko`), used only if VOICEVOX is unavailable. Reply `kyoko`.

The service also tries to restart the VOICEVOX engine once before falling back to Kyoko.

## Install the VOICEVOX engine and choose a speaker

The code looks for the engine at `runtime/voicevox_engine/run` (`voicevox_engine` in `voice/config.py`). It starts the engine itself on `http://127.0.0.1:50021`. Development used VOICEVOX engine 0.25.2.

1. Download the VOICEVOX engine for macOS from the releases page of the official `VOICEVOX/voicevox_engine` repository. *Exact archive name: to be verified.*
2. Unpack it so that the executable is `runtime/voicevox_engine/run`, next to `engine_internal/`, `model/` and `resources/`.
3. If macOS blocks the binary (unverified developer), allow it in System Settings > Privacy & Security. *Unblocking command: to be verified.*
4. Choose your speaker in `settings.json`, key `voice_service.voice.speaker`. It is the integer identifier of a VOICEVOX speaker. The original value is `30`; everyone picks their own. While the engine runs, `GET http://127.0.0.1:50021/speakers` lists the identifiers.
5. Neighbouring settings in the same block: `speed`, `intonation`, `pitch`, `effect` (the "inner voice" effect, `1` by default) and `use_rvc`.
6. The "world voice" (announcements) uses another speaker, `voice_service.world_speaker` (14 by default), without RVC conversion.

**Credit.** VOICEVOX voices require displaying "VOICEVOX:<speaker name>". The menu bar menu does this. Read the terms of use of the voice you choose.

## Add an RVC model (optional)

1. Get an RVC v2 model that you have the right to use.
2. Put a `.pth` file and, preferably, an `.index` file in `voices/rvc/`.
3. One model at a time: the first `.pth` file in alphabetical order is loaded, with the first `.index`.
4. Keep `use_rvc` set to `true` in `settings.json`. The model reloads automatically when the files change.
5. On first use, `rvc-python` downloads its base models (`hubert_base.pt`, `rmvpe.pt`, `rmvpe.onnx`) from Hugging Face. You need a connection once.

The first-launch screen also checks the engine and the model. It can open the models folder; drop your files there, then click Refresh.

**Legal reminder.** Only use a model you have the right to use. Never reproduce the voice of a real person without their consent. The `.pth` and `.index` files are ignored by git and must not be published.

## Check which voice is active

The service reply has a `voice` field:

| Value | Meaning |
|---|---|
| `voicevox+rvc` | Full voice. |
| `voicevox` | Base voice, no conversion. |
| `kyoko` | macOS fallback: VOICEVOX is unavailable. |

The `warnings` array explains each fallback, for example "rvc: aucun modèle dans voices/rvc" (no model in voices/rvc). In the menu bar menu (Sage icon), Debug > Log voix (voice log) follows what is heard and said.

## Speed and intonation from the menu

Once the Sage owns the "Chosen Voice" skill (earned when a voice model is installed), a "Voice" entry appears in the ring menu. It sets the speed and the intonation, by click or by voice, and the change applies right away.

## Listening: Whisper and language

In `settings.json`, block `voice_service.listen`:

| Key | Meaning | Default |
|---|---|---|
| `model` | MLX Whisper model, downloaded from Hugging Face on first use (*exact cache folder: to be verified*) | `mlx-community/whisper-large-v3-turbo` |
| `language` | The language Whisper listens in. The app changes it live to follow the interface language, so you normally leave it alone. | `fr` |
| `silence_ms` | Silence that ends a sentence | `700` |
| `threshold` | Voice detection threshold | `0.5` |
| `wake_variants` | Optional list of mishearings of "Grand Sage" / "Great Sage" to accept | none |

## Test the voice

From the repository root. Test a sentence (prints the JSON, then plays it with `afplay`):

```sh
runtime/rvc-venv/bin/python -m voice --say "告。成功しました。"
```

Run the service alone:

```sh
runtime/rvc-venv/bin/python -m voice             # microphone + voice
runtime/rvc-venv/bin/python -m voice --no-listen # voice only
```

The service listens only on `ws://127.0.0.1:8765`. Its protocol is described in `voice/README.md` in the repository.

## Troubleshooting

1. **Nothing is heard.** Run `--say`. Read `voice` and `warnings` in the output. Check the output volume.
2. **`voice` is `kyoko`.** The engine is missing or does not start. Check that `runtime/voicevox_engine/run` exists and is executable.
3. **`voice` is `voicevox` while you expect RVC.** Check that a `.pth` is in `voices/rvc/`, that `use_rvc` is `true`, and read `warnings`.
4. **The Sage does not hear you.** Allow the microphone for the app (System Settings > Privacy > Microphone). The service writes "micro indisponible" (microphone unavailable) on stderr. The keyboard shortcut still works.
5. **Crash when loading RVC.** The project sets `KMP_DUPLICATE_LIB_OK=TRUE` and `OMP_NUM_THREADS=1`. Do not remove them.
6. **Another interpreter.** The `app.python` key in `settings.json` gives the Python the app uses (`runtime/rvc-venv/bin/python`).

More answers: [FAQ and troubleshooting](FAQ-and-troubleshooting).
