[English](FAQ-and-troubleshooting) · **Français**

# FAQ et dépannage

## Général

**Le dépôt contient-il une voix ?**
Non. Il ne fournit aucune voix, aucun modèle et aucun audio tiers. Tu apportes un locuteur VOICEVOX et, si tu veux, un modèle RVC. Voir [Configurer la voix](Voice-setup-fr).

**Puis-je l'utiliser sans Claude ?**
Oui, avec Codex, en analyse en lecture seule. Un fournisseur d'IA locale arrive bientôt mais ne peut pas encore être choisi. Voir [Fournisseurs](Providers-fr).

**Puis-je l'essayer sans installer de voix ni de fournisseur ?**
Oui : `npm run app:fake` depuis `app/` lance une démo sans voix ni cerveau réels.

**Marche-t-il sur un Mac Intel, sous Windows ou Linux ?**
Il demande macOS sur Apple Silicon : le runtime utilise `mlx-whisper` et le GPU `mps`.

**Existe-t-il en anglais ?**
L'interface existe en français et en anglais américain. La voix parlée reste japonaise dans les deux. Voir [Premier lancement et commandes](First-launch-and-commands-fr#langue-de-linterface).

**Où sont mes données ?**
Dans `data/`, dans le dossier du projet, et dans `~/Library/Application Support/Grand Sage/`. Voir [Confidentialité et sécurité](Privacy-and-security-fr).

**L'application installée a-t-elle encore besoin du dossier du projet ?**
Oui. Le paquet ne contient que l'interface et le cerveau. Le runtime de voix, `settings.json` et `data/` restent dans le dossier du projet.

## Voix et écoute

**Rien n'est entendu.**
Lance `runtime/rvc-venv/bin/python -m voice --say "告。成功しました。"` depuis la racine du dépôt. Lis `voice` et `warnings` dans la sortie. Vérifie le volume de sortie.

**La voix est celle de macOS (Kyoko).**
Le moteur VOICEVOX est absent ou ne démarre pas. Vérifie que `runtime/voicevox_engine/run` existe et est exécutable.

**Mon modèle RVC n'est pas utilisé.**
Vérifie qu'un `.pth` est dans `voices/rvc/`, que `use_rvc` est `true` dans `settings.json`, et lis `warnings`.

**Le Sage ne m'entend pas.**
Autorise le micro pour l'application (Réglages Système > Confidentialité > Micro). Le raccourci `Ctrl/Cmd+Maj+Espace` reste utilisable, et tu peux cliquer sur l'orbe pour taper.

**Le Sage entend mal son nom.**
Ajoute les mauvaises écoutes dans `voice_service.listen.wake_variants` de `settings.json`.

**Plantage au chargement de RVC.**
Garde `KMP_DUPLICATE_LIB_OK=TRUE` et `OMP_NUM_THREADS=1`, que le projet fixe.

**Le Sage se tait mais fonctionne.**
Il est peut-être en mode muet. Dis « tu peux parler » ("you can speak").

## Fournisseurs

**Claude est « trouvé, non connecté ».**
Lance `claude auth login` dans un terminal.

**Une tâche Codex échoue tout de suite.**
Codex est peut-être absent ou déconnecté : lance `codex login`. Si le Sage ne peut pas vérifier le bac à sable de Codex, Codex n'est pas lancé et le message propose de mettre Codex à jour ou de repasser à Claude. Un dossier de projet qui contient ton dossier personnel ou un dossier temporaire, ou dont le chemin contient `"`, `\`, `*`, `?`, `[`, `]`, `{` ou `}`, est refusé.

## Données et clés

**J'ai changé de Mac et le Sage demande une phrase.**
L'élément du Trousseau qui contient ta clé de données manque. Saisis la phrase de secours affichée au premier démarrage. Fermer cette fenêtre quitte sans toucher aux données.

**Comment tout effacer ?**
« Tout oublier » dans la fenêtre Mémoire oublie la mémoire et les préférences apprises. Pour un effacement complet, supprime `data/`, `~/Library/Application Support/Grand Sage/` et ton dépôt de sauvegarde sur GitHub.

## Coach League

**Le coach n'affiche rien.**
League doit tourner en mode sans bordure ou fenêtré, pas en plein écran exclusif. Vérifie aussi que le coach est activé et pas caché (« Grand Sage, montre »).

**La sélection des champions n'affiche aucun plan.**
C'est normal : la table de parties livrée aujourd'hui est vide. Voir [Coach League of Legends](League-of-Legends-coach-fr).

**Où sont les profils des joueurs et le pourcentage de victoire ?**
Les profils des joueurs sont retirés de l'app publique. Le pourcentage de victoire demande un modèle entraîné qui n'est pas encore livré. Voir [Coach League of Legends](League-of-Legends-coach-fr).

## Toujours bloqué ?

Ouvre une issue sur le dépôt. N'y publie ni données personnelles, ni jetons, ni contenu de sauvegarde. Pour une vulnérabilité, suis [SECURITY.fr.md](https://github.com/Naflase/Great-Sage/blob/main/SECURITY.fr.md).
