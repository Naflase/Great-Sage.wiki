[English](Privacy-and-security) · **Français**

# Confidentialité et sécurité

Cette page est un résumé. Le texte complet, avec l'inventaire des données, la conservation et les droits RGPD, est [docs/PRIVACY.fr.md](https://github.com/Naflase/Great-Sage/blob/main/docs/PRIVACY.fr.md). La politique de vulnérabilités est [SECURITY.fr.md](https://github.com/Naflase/Great-Sage/blob/main/SECURITY.fr.md).

## En bref

- Le Sage est une application macOS locale. Il n'y a pas de serveur du projet : l'auteur ne reçoit rien.
- Ni analytique, ni télémétrie.
- Mémoire, croissance, journal et temps de travail restent sur ton Mac, dans `data/`, que git ignore.
- La voix et la reconnaissance vocale tournent en local.

## Ce qui quitte ton Mac

| Destination | Quoi | Quand |
|---|---|---|
| Anthropic, via Claude Code | Tes demandes et le contexte dont une tâche a besoin | À chaque demande, si tu as choisi Claude |
| OpenAI, via Codex | Ta demande, les consignes du Sage et chaque fichier que Codex lit dans le projet | À chaque demande, si tu as choisi Codex |
| Anthropic, outil de recherche web | La ville et les sujets d'actualité (et la date) | Une fois le matin, seulement après ton oui à la météo ou aux actualités |
| Un dépôt GitHub privé que tu configures | Une sauvegarde chiffrée | Seulement si tu l'actives, au plus une fois toutes les 24 h |
| Hugging Face | Téléchargements de modèles (Whisper, RVC de base) | Au premier usage |
| VOICEVOX | Le téléchargement du moteur | Quand tu l'installes |
| Qui que ce soit | Rien venant du coach League | Jamais |

Ton prénom n'est pas envoyé à Claude. Voir [Fournisseurs](Providers-fr) pour ce que Codex peut lire.

## Services locaux

- Le service voix n'écoute que `127.0.0.1:8765`.
- Les battements arrivent sur un port local protégé par un jeton. Le fichier du jeton est en mode 0600.

## Chiffrement au repos

- Les fichiers de données personnelles (mémoire, journal, temps de travail, suggestions, ton prénom, progression, rituels, apprentissage) sont chiffrés en AES-256-GCM.
- La clé des données est dans le Trousseau macOS.
- Au premier démarrage, le Sage affiche une **phrase de secours** une seule fois. Elle te sert si l'élément du Trousseau est perdu (nouveau Mac, réinstallation). Le Sage lui-même ne la stocke ni ne la journalise jamais.

## Sauvegarde

Désactivée tant que tu ne la configures pas. Si tu l'actives, `data/*.json` part chiffré (AES-256-GCM, clé dans le Trousseau macOS) vers un dépôt GitHub privé que tu fournis.

## Tes contrôles

- **Exporter :** « Exporter mes données » (menu en anneau ou menu de la barre) écrit un fichier JSON, après confirmation. Il est en clair : protège-le.
- **Oublier :** « Tout oublier » dans la fenêtre Mémoire.
- **Effacement complet :** supprime `data/`, `~/Library/Application Support/Grand Sage/` et ton dépôt de sauvegarde.
- **Mode de confirmation :** le Sage demande avant d'agir selon ce réglage (voir [Premier lancement et commandes](First-launch-and-commands-fr)).
- **Battements :** consentement par projet et pause globale dans l'[extension VS Code](VS-Code-extension-fr).

## Ne publie jamais

- Ton dossier `data/`.
- Tes modèles de voix `.pth` / `.index`.
- Ta sauvegarde.

## Signaler un problème

- Une vulnérabilité : signale-la en privé avec le signalement privé de vulnérabilité de GitHub (onglet **Security** du dépôt, puis **Report a vulnerability**). N'ouvre pas d'issue publique pour cela. Voir [SECURITY.fr.md](https://github.com/Naflase/Great-Sage/blob/main/SECURITY.fr.md).
- Tout autre problème : le gestionnaire d'issues du dépôt. N'y publie ni données personnelles, ni jetons, ni contenu de sauvegarde.
