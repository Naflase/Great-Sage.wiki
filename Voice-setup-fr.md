[English](Voice-setup) · **Français**

# Configurer la voix

Le dépôt ne fournit **aucune voix, aucun modèle et aucun audio tiers**. Tu apportes les tiens et tu respectes les conditions de chaque outil et de chaque voix que tu choisis.

Le Sage parle japonais, dans les deux langues de l'interface. Les sous-titres et l'interface sont traduits.

## Les trois couches de voix

Trois couches existent, essayées dans cet ordre :

1. **VOICEVOX + RVC.** La voix de base VOICEVOX est convertie avec ton modèle RVC. Réponse `voicevox+rvc`.
2. **VOICEVOX seul.** Utilisé si aucun modèle RVC n'est présent, si `use_rvc` vaut `false` ou si la conversion échoue. Réponse `voicevox`.
3. **Kyoko.** La voix japonaise intégrée de macOS (`say -v Kyoko`), utilisée seulement si VOICEVOX est indisponible. Réponse `kyoko`.

Le service tente aussi de redémarrer le moteur VOICEVOX une fois avant de se rabattre sur Kyoko.

## Installer le moteur VOICEVOX et choisir un locuteur

Le code cherche le moteur dans `runtime/voicevox_engine/run` (`voicevox_engine` dans `voice/config.py`). Il le démarre lui-même sur `http://127.0.0.1:50021`. Le développement utilisait le moteur VOICEVOX 0.25.2.

1. Télécharge le moteur VOICEVOX pour macOS depuis la page des versions du dépôt officiel `VOICEVOX/voicevox_engine`. *Nom exact de l'archive : à vérifier.*
2. Décompresse-le pour que l'exécutable soit `runtime/voicevox_engine/run`, à côté de `engine_internal/`, `model/` et `resources/`.
3. Si macOS bloque le binaire (développeur non vérifié), autorise-le dans Réglages Système > Confidentialité et sécurité. *Commande de déblocage : à vérifier.*
4. Choisis ton locuteur dans `settings.json`, clé `voice_service.voice.speaker`. C'est l'identifiant entier d'un locuteur VOICEVOX. La valeur d'origine est `30` ; chacun choisit le sien. Quand le moteur tourne, `GET http://127.0.0.1:50021/speakers` liste les identifiants.
5. Réglages voisins du même bloc : `speed`, `intonation`, `pitch`, `effect` (l'effet « voix intérieure », `1` par défaut) et `use_rvc`.
6. La « voix du monde » (annonces) utilise un autre locuteur, `voice_service.world_speaker` (14 par défaut), sans conversion RVC.

**Crédit.** Les voix VOICEVOX exigent d'afficher « VOICEVOX:<nom du locuteur> ». Le menu de la barre le fait. Lis les conditions d'utilisation de la voix que tu choisis.

## Ajouter un modèle RVC (facultatif)

1. Procure-toi un modèle RVC v2 que tu as le droit d'utiliser.
2. Dépose dans `voices/rvc/` un fichier `.pth` et, de préférence, un fichier `.index`.
3. Un seul modèle à la fois : le premier `.pth` par ordre alphabétique est chargé, avec le premier `.index`.
4. Garde `use_rvc` à `true` dans `settings.json`. Le modèle se recharge tout seul quand les fichiers changent.
5. Au premier usage, `rvc-python` télécharge ses modèles de base (`hubert_base.pt`, `rmvpe.pt`, `rmvpe.onnx`) depuis Hugging Face. Il faut une connexion une fois.

L'écran du premier lancement vérifie aussi le moteur et le modèle. Il peut ouvrir le dossier des modèles ; dépose-y tes fichiers, puis clique sur Rafraîchir.

**Rappel légal.** N'utilise qu'un modèle que tu as le droit d'utiliser. Ne reproduis jamais la voix d'une personne réelle sans son consentement. Les fichiers `.pth` et `.index` sont ignorés par git et ne doivent pas être publiés.

## Vérifier quelle voix est active

La réponse du service contient un champ `voice` :

| Valeur | Sens |
|---|---|
| `voicevox+rvc` | Voix complète. |
| `voicevox` | Voix de base, sans conversion. |
| `kyoko` | Repli macOS : VOICEVOX est indisponible. |

Le tableau `warnings` explique chaque repli, par exemple « rvc: aucun modèle dans voices/rvc ». Dans le menu de la barre (icône du Sage), Debug > Log voix suit ce qui est entendu et dit.

## Vitesse et intonation depuis le menu

Dès que le Sage possède la compétence « Voix choisie » (gagnée quand un modèle de voix est installé), une entrée « Voix » apparaît dans le menu en anneau. Elle règle la vitesse et l'intonation, au clic ou à la voix, et le changement s'applique tout de suite.

## Écoute : Whisper et langue

Dans `settings.json`, bloc `voice_service.listen` :

| Clé | Sens | Défaut |
|---|---|---|
| `model` | Modèle Whisper MLX, téléchargé depuis Hugging Face au premier usage (*dossier de cache exact : à vérifier*) | `mlx-community/whisper-large-v3-turbo` |
| `language` | La langue dans laquelle Whisper écoute. L'application la change à chaud pour suivre la langue de l'interface ; tu n'as normalement pas à y toucher. | `fr` |
| `silence_ms` | Silence qui termine une phrase | `700` |
| `threshold` | Seuil de détection de voix | `0.5` |
| `wake_variants` | Liste facultative de mauvaises écoutes de « Grand Sage » / « Great Sage » à accepter | aucune |

## Tester la voix

Depuis la racine du dépôt. Tester une phrase (affiche le JSON, puis la joue avec `afplay`) :

```sh
runtime/rvc-venv/bin/python -m voice --say "告。成功しました。"
```

Lancer le service seul :

```sh
runtime/rvc-venv/bin/python -m voice             # micro + voix
runtime/rvc-venv/bin/python -m voice --no-listen # voix seulement
```

Le service n'écoute que `ws://127.0.0.1:8765`. Son protocole est décrit dans `voice/README.md`, dans le dépôt.

## Dépannage

1. **Rien n'est entendu.** Lance `--say`. Lis `voice` et `warnings` dans la sortie. Vérifie le volume de sortie.
2. **`voice` vaut `kyoko`.** Le moteur est absent ou ne démarre pas. Vérifie que `runtime/voicevox_engine/run` existe et est exécutable.
3. **`voice` vaut `voicevox` alors que tu attends RVC.** Vérifie qu'un `.pth` est dans `voices/rvc/`, que `use_rvc` est `true`, et lis `warnings`.
4. **Le Sage ne t'entend pas.** Autorise le micro pour l'application (Réglages Système > Confidentialité > Micro). Le service écrit « micro indisponible » sur stderr. Le raccourci clavier reste utilisable.
5. **Plantage au chargement de RVC.** Le projet fixe `KMP_DUPLICATE_LIB_OK=TRUE` et `OMP_NUM_THREADS=1`. Ne les retire pas.
6. **Autre interpréteur.** La clé `app.python` de `settings.json` indique le Python utilisé par l'application (`runtime/rvc-venv/bin/python`).

D'autres réponses : [FAQ et dépannage](FAQ-and-troubleshooting-fr).
