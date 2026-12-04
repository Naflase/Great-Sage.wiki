[English](Installation) · **Français**

# Installation

## Prérequis

- macOS sur Apple Silicon. Le runtime utilise `mlx-whisper` et le GPU `mps`.
- Un Node.js récent et npm. Le projet a été développé avec Node 25.
- Python 3.10. C'est la version de `runtime/rvc-venv` (Python 3.10.19, créé avec `uv`).
- `ffmpeg` dans le PATH (effet de voix, repli Kyoko).
- Un fournisseur :
  - Claude Code installé et connecté à ton compte. Le cerveau utilise le Claude Agent SDK avec ta connexion.
  - Ou la CLI Codex d'OpenAI, installée et connectée.
- L'autorisation du micro pour l'application. macOS la demande au premier lancement.
- Facultatif : Visual Studio Code, Cursor ou VSCodium, pour les battements de temps de travail.

## 1. Récupérer le code

```sh
git clone https://github.com/Naflase/Great-Sage.git
cd Great-Sage
```

Toutes les commandes ci-dessous partent de la racine du dépôt.

## 2. Installer l'application

```sh
cd app
npm ci
npm test            # vérification rapide, optionnelle
```

## 3. Créer l'environnement Python

Le service voix tourne dans `runtime/rvc-venv`. Reviens d'abord à la racine du dépôt (`cd ..`).

> **À vérifier.** La commande de création n'est pas dans le dépôt, seulement l'installation des dépendances.

```sh
uv venv --python 3.10 runtime/rvc-venv
VIRTUAL_ENV=$PWD/runtime/rvc-venv uv pip install -r voice/requirements.txt
```

L'application trouve ce Python grâce à la clé `app.python` de `settings.json` (`runtime/rvc-venv/bin/python` par défaut).

## 4. Ajouter une voix

Télécharge le moteur VOICEVOX et, si tu veux, ajoute un modèle RVC. Suis [Configurer la voix](Voice-setup-fr). Sans VOICEVOX, le Sage se rabat sur Kyoko, la voix intégrée de macOS.

## 5. Te connecter à ton fournisseur

L'écran du premier lancement vérifie ton fournisseur et affiche une indication si tu n'es pas connecté :

```sh
claude auth login    # Claude Code
codex login          # Codex
```

Voir [Fournisseurs](Providers-fr).

## 6. Lancer

Lancer l'application depuis les sources (compile puis ouvre Electron) :

```sh
cd app
npm run app
```

Variante de démonstration sans voix ni cerveau réels :

```sh
npm run app:fake
```

Installer « Grand Sage.app » dans `/Applications` :

```sh
npm run package
```

Le paquet ne contient que l'interface et le cerveau. Le runtime de voix, `settings.json` et `data/` restent dans le dossier du projet : garde ce dossier.

Une icône apparaît dans la barre de menus. Autorise le micro quand macOS le demande. Ensuite, lis [Premier lancement et commandes](First-launch-and-commands-fr).

## Autres scripts

Depuis `app/` :

| Commande | Ce qu'elle fait |
|---|---|
| `npm run build` | Compile l'application dans `dist/`. |
| `npm run typecheck` | Vérifie les types TypeScript. |
| `npm run brain -- "<demande>"` | Lance le cerveau en ligne de commande. |

Les scripts du coach League (`npm run coach:*`) sont sur [Coach League of Legends](League-of-Legends-coach-fr). Les commandes de test sont sur [Développement](Development-fr).
