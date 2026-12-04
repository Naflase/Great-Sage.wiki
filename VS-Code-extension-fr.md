[English](VS-Code-extension) · **Français**

# Extension VS Code et agents IA

L'extension « Grand Sage — battements » envoie au Sage des battements de temps de travail. Ils nourrissent la croissance et les compétences de langage. Elle porte aussi les explications du [mode apprentissage](Learn-mode-fr). Elle marche dans VS Code, Cursor et VSCodium, et suit la langue d'affichage de l'éditeur (anglais ou français).

## Installer

Application lancée, construis le paquet depuis la racine du dépôt :

```sh
cd editors/vscode
npm install && npm run package
```

Installe-le :

```sh
code --install-extension grand-sage-battements-0.1.0.vsix
```

`cursor` et `codium` fonctionnent de la même façon.

## Consentement et pause

1. Au premier fichier d'un projet, l'extension demande « Autoriser Grand Sage à observer ce projet ? ». Sans « Oui », rien n'est envoyé.
2. Change le choix avec la commande « Grand Sage : autoriser ou refuser l'observation de ce projet ».
3. « Grand Sage : pause / reprise de l'observation » coupe tout.
4. « Grand Sage : lecture des dépendances de ce projet (activer / désactiver) » est une option distincte, par projet.

## Ce qui part

Vers `127.0.0.1` uniquement, avec un jeton local :

- par battement : l'heure, le projet, le chemin relatif du fichier, le langage, la branche git, écriture ou non, et l'éditeur ;
- si tu actives l'option : les noms des dépendances (`package.json`, `pyproject.toml`, `requirements.txt`, `Cargo.toml`, `go.mod`).

Jamais le contenu des fichiers. Les fichiers ignorés par git, les secrets et les fichiers protégés sont écartés.

**Projet ouvert.** Au démarrage, au retour du focus de la fenêtre et au changement de dossier, l'extension envoie aussi le chemin du dossier ouvert et le nom de l'éditeur (`POST /projet`), rien d'autre. Cela vaut pour tout projet ouvert, même sans consentement par projet, mais jamais pendant la pause globale. Le Sage s'en sert pour reprendre ton projet (tâches, `TODO`, commits), en lecture seule et en local. Pour exclure un projet, liste-le dans `rituels.projetsExclus` de `settings.json`.

## Agents IA

Claude Code et Codex peuvent aussi faire compter leur travail.

1. Menu en anneau → « Agents » → « Claude Code » ou « Codex ».
2. Le Sage montre le changement exact de `~/.claude/settings.json` (Claude Code) ou de `~/.codex/hooks.json` (Codex), puis l'écrit.
3. Une copie du fichier d'origine est gardée dans `~/Library/Application Support/Grand Sage/agents-backups/` quand le Sage peut en faire une.

- Leur temps apparaît en « dont agents » dans l'onglet Code de la fenêtre Croissance.
- Les fichiers ignorés par git n'envoient rien.
- « Pause des agents » n'envoie et n'enregistre rien, mais garde les crochets.
- « Déconnecter » ne retire que les entrées du Sage, et cesse de recevoir les battements de cet agent, même d'une session déjà lancée.
- La surveillance des fichiers est un repli par projet, désactivé par défaut.

Les autres agents peuvent envoyer des battements par la commande `grand-sage-beat` ou l'API locale. Voir [docs/agents.fr.md](https://github.com/Naflase/Great-Sage/blob/main/docs/agents.fr.md).

## Voir aussi

- [Mode apprentissage](Learn-mode-fr) : les explications dans l'éditeur.
- [Confidentialité et sécurité](Privacy-and-security-fr) : la conservation des battements.
