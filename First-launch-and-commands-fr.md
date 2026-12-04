[English](First-launch-and-commands) · **Français**

# Premier lancement et commandes

## Premier lancement

1. Lance l'application (`npm run app` depuis `app/`, ou « Grand Sage.app »). Une icône apparaît dans la barre de menus.
2. Autorise le micro quand macOS le demande.
3. Les écrans du premier lancement te guident :
   - une courte introduction, que tu peux passer ;
   - une vérification de la voix : le moteur VOICEVOX et ton modèle RVC (voir [Configurer la voix](Voice-setup-fr)) ;
   - ton prénom, facultatif, avec sa prononciation en katakana si tu veux, et si le Sage peut le dire à voix haute. Ton prénom reste sur ce Mac ;
   - le fournisseur : Claude ou Codex (l'IA locale est marquée « bientôt »). Voir [Fournisseurs](Providers-fr) ;
   - la langue de l'interface ;
   - une phrase de secours pour tes données chiffrées, affichée une seule fois. Note-la en lieu sûr (voir [Confidentialité et sécurité](Privacy-and-security-fr)).

Le premier lancement donne aussi au Sage ses premières compétences (voir [Compétences et croissance](Skills-and-growth-fr)). « Rejouer l'intro », dans le menu en anneau, remontre l'introduction.

## Réveiller le Sage

- Dis « Grand Sage » puis ta demande, ou « Grand Sage » seul puis la demande. « Great Sage » marche aussi, dans les deux langues.
- Le raccourci `Ctrl/Cmd+Maj+Espace` (`app.hotkey`) réveille le Sage sans parler.
- Pour taper : clique sur l'orbe, écris la demande, valide.

## Commandes vocales

Les commandes vocales sont comprises en français et en anglais, quelle que soit la langue de l'interface. Un mot de mode ou une phrase d'interrupteur ne compte que s'il forme toute la commande : « apprends-moi la récursion » reste une demande normale.

| Dis (français) | Anglais | Ce que ça fait |
|---|---|---|
| « Grand Sage », puis une demande | "Great Sage", then a request | Exécute la demande. |
| « oui » / « non » | "yes" / "no" | Répond à une confirmation. Toute négation vaut non. |
| « oui pour tout » | "yes to all" | Accepte tout le reste de la tâche. |
| « Grand Sage, stop » (ou « arrête », « halte ») | "Great Sage, stop" (or "cancel") | Arrête la tâche. Échap marche aussi. |
| « Grand Sage, menu » | "Great Sage, menu" | Ouvre le menu en anneau. |
| « tais-toi » / « mode muet » | "mute" / "mute mode" | Mode muet, sans arrêter la tâche en cours. |
| « tu peux parler » / « mode voix » | "you can speak" / "unmute" | Quitte le mode muet. |
| « apprends-moi » / « mode apprendre » | "teach me" / "learning mode" | [Mode apprentissage](Learn-mode-fr). |
| « mode direct » | "direct mode" | Revient aux réponses directes. |
| « utilise Claude » / « utilise Codex » | "use Claude" / "use Codex" | Change de fournisseur. |
| « ouvre YouTube » | "open YouTube" | Ouvre un raccourci nommé (voir plus bas). |
| « active la recherche libre » / « coupe la recherche libre » | "enable free search" / "disable free search" | Un interrupteur de confiance, une fois sa compétence possédée. Voir [Confiance et routines](Trust-and-routines-fr). |
| « active le coach » / « désactive le coach » | "turn on the coach" / "turn off the coach" | Le [coach League of Legends](League-of-Legends-coach-fr). |

Les routines et le mode apprentissage ont leurs propres phrases : voir [Confiance et routines](Trust-and-routines-fr) et [Mode apprentissage](Learn-mode-fr).

## Le menu en anneau

Dis « Grand Sage, menu » ou clique. Puis dis le nom d'une entrée ou clique dessus. « retour » revient à la page principale ; « stop », « annule » ou « ferme » ferme le menu.

| Entrée | Ce qu'elle fait |
|---|---|
| Croissance | La fenêtre Croissance : rang, compétences, temps de travail. |
| Confirmations | Mode de confirmation : Toujours demander, Actions risquées, Automatique. |
| Mémoire | La fenêtre Mémoire : ce dont le Sage se souvient, et « Tout oublier ». |
| Amélioration | La fenêtre Amélioration (voir [Compétences et croissance](Skills-and-growth-fr)). |
| Rejouer l'intro | Remontre l'introduction du premier lancement. |
| Exporter mes données | Écrit tes données dans un fichier JSON, après confirmation. |
| Recharger / Mettre à jour | Redémarre le Sage / le met à jour. |
| Thème | Passe au thème de couleurs suivant que tu possèdes. |
| Mode muet | Comme dire « tais-toi ». |
| Aide au code | Direct ou Apprendre (voir [Mode apprentissage](Learn-mode-fr)). |
| Lecture des fichiers : oui pour tout | Retire le « oui pour tout » du mode apprentissage pour le projet courant. |
| Fournisseur | Claude ou Codex. |
| Langue | Auto (système), français, anglais. |
| Agents | Connecte les crochets de Claude Code ou de Codex (voir [Extension VS Code](VS-Code-extension-fr)). |
| Voix | Vitesse et intonation. Affichée une fois la compétence « Voix choisie » possédée. |
| Confiance | Les interrupteurs de confiance. Affichée dès qu'une de leurs compétences est possédée. |
| Coach League | Les interrupteurs du coach. |

Le menu de la barre (icône du Sage) contient aussi le mode de confirmation, le sous-menu Coach League et Debug > Log voix.

## Mode de confirmation

Trois modes : **Toujours demander** (par défaut), **Actions risquées** seulement, **Automatique**. Choisis-le dans le menu en anneau (Confirmations) ou dans le menu de la barre. Les commandes dangereuses, les fichiers sensibles, les chemins hors du projet et les fichiers privés de l'application restent toujours demandés ou refusés.

## Raccourcis nommés

`app.raccourcis` dans `settings.json` associe un nom à `https://…` ou à `app:<Nom>` :

```json
"raccourcis": {
  "YouTube": "https://www.youtube.com",
  "Discord": "app:Discord"
}
```

Puis dis « ouvre YouTube » ou « lance Discord ».

## Langue de l'interface

- Deux langues : français et anglais américain. Le réglage est `app.language` dans `settings.json` : `auto` (par défaut : anglais si le système est en anglais, français sinon), `fr` ou `en`.
- Choisis-la au premier lancement, ou plus tard : « Grand Sage, menu », puis « langue ». La page propose automatique, français et anglais. Le choix s'applique à chaud, y compris la langue d'écoute de Whisper.
- Le personnage s'appelle « Grand Sage » en français et « Great Sage » en anglais. Le mot d'éveil accepte les deux, dans l'une ou l'autre langue.
- Un mauvais choix peut toujours être corrigé à la voix, puisque les deux langues sont comprises.
- Les consignes envoyées au fournisseur suivent la langue de l'interface.
- La voix parlée reste japonaise dans les deux langues.
