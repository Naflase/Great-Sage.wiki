[English](Learn-mode) · **Français**

# Mode apprentissage

En mode apprentissage, le Sage explique le code au lieu de l'écrire à ta place. Il construit une feuille de route pour un projet, propose des étapes que tu écris toi-même et joue de courtes explications animées. Il fonctionne avec l'[extension VS Code](VS-Code-extension-fr).

## L'activer ou le couper

- Dis « Grand Sage, apprends-moi » ou « mode apprendre » ("teach me", "learning mode").
- Dis « mode direct » ("direct mode") pour revenir aux réponses directes.
- Ou utilise « Aide au code » dans le menu en anneau : Direct ou Apprendre.
- Sur un nouveau projet, le Sage peut proposer le mode apprentissage. Réponds « D'accord », « Pas pour ce projet », « Mode direct » ou « Plus tard ».

## La feuille de route

1. Le Sage demande ce que tu veux construire, puis confirme ton objectif.
2. Il propose une feuille de route de 4 à 8 étapes. Chaque étape est quelque chose que **tu** écris : un titre, une durée et au plus 3 fichiers. Aucun code n'est donné.
3. Tu peux la modifier, ajouter une étape, la réordonner, puis dire « c'est bon ».

Pour construire la feuille de route, le Sage ne lit un fichier que si tu l'indiques dans `apprentissage.fichiersFeuille`, ou s'il demande et que tu réponds Oui, Oui pour tout ou Non. « Oui pour tout » ne vaut que pour ce projet. Les fichiers sensibles restent refusés même alors.

## Les explications

Dans le menu contextuel JavaScript/TypeScript de VS Code, **▶ Expliquer avec le Sage** ouvre le panneau animé. Les commandes `grandSage.explain` (le symbole courant) et `grandSage.explainAt` (la fonction sous le curseur) font de même.

Claude ne reçoit que le nom du projet et l'extrait expliqué, de 10 à 25 lignes. Jamais un fichier entier ni le projet. Les lignes qui ressemblent à des secrets sont masquées.

## Commandes vocales

| Dis | Anglais | Ce que ça fait |
|---|---|---|
| « explique ça » | "explain this" | Explique le code courant. |
| « lance » | "start" | Lance l'animation de l'étape. |
| « rejoue » / « ralentis » / « passe » | "replay" / "slower" / "skip" | Pilote l'animation. |
| « compris » / « à revoir » | "understood" / "review later" | Marque la notion. |
| « plus de détails » / « montre le code » | "more details" / "show me the code" | Plus d'aide. |
| « zoome » / « remonte » / « montre la carte » / « montre le trajet » | "zoom in" / "go up" / "show the map" / "show the route" | Change le zoom. |
| « niveau débutant » / « niveau intermédiaire » | "beginner level" / "intermediate level" | Règle le niveau d'explication. |
| « ma feuille de route » / « ce que je sais » | "my roadmap" / "what I know" | Montre la feuille de route ou ce que tu sais. |
| « ajoute une étape : … » | "add a step: …" | Ajoute une étape. |
| « plus tard » / « je connais » / « pas pour ce projet » | "later" / "I know this" / "not for this project" | Répond à une proposition. |
| « pause une heure » | "pause for an hour" | Plus de suggestions pendant une heure. |
| « lance les tests sans demander pour ce projet » | "run the tests without asking for this project" | Lance les tests de ce projet sans redemander. |
| « demande avant les tests » | "ask before running tests" | Redemande avant les tests. |
| « demande avant de lire mes fichiers » | "ask before reading my files" | Retire le « oui pour tout ». |

L'entrée « Lecture des fichiers : oui pour tout » du menu en anneau le retire aussi pour le projet courant.

## Tests et révision

- Les tests du projet ne tournent qu'après ta confirmation, ou automatiquement pour les projets listés dans `apprentissage.testsAuto`. Ils s'exécutent dans le terminal visible de l'éditeur.
- Le Sage se souvient des notions à revoir et peut proposer une courte révision le lendemain.

## Réglages

Dans `settings.json`, bloc `apprentissage` :

| Clé | Sens | Défaut |
|---|---|---|
| `auto` | Propositions automatiques | `true` |
| `niveau` | `debutant` ou `intermediaire` | `debutant` |
| `fichiersFeuille` | Motifs de fichiers que la feuille de route peut lire sans demander | vide |
| `testsAuto` | Projets dont les tests tournent sans redemander | vide |

La pause bloque les propositions automatiques et les vérifications d'étape ; les commandes explicites d'explication restent disponibles.

Les données d'apprentissage (`apprentissage.json`, `explications.json`, `progression.json`) sont chiffrées, exportées et sauvegardées. Avec Codex, le mode apprentissage n'enregistre pas de notions. Voir [Confidentialité et sécurité](Privacy-and-security-fr).
