[English](League-of-Legends-coach) · **Français**

# Coach League of Legends

Le coach est **facultatif et désactivé par défaut**. Rien n'est lu tant que tu ne l'actives pas.

La mention légale que Riot Games demande aux produits qui utilisent ses jeux et son API (en anglais, telle quelle) :

> Grand Sage isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

> **Pas encore vérifié.** Rien n'a été vérifié sur un vrai client League. Les faits sur le client viennent de la documentation publique et sont marqués « à confirmer » dans le code.

## Les règles que suit le coach

- Il ne lit que les API locales officielles de Riot, sur ton Mac : la Live Client Data API pendant la partie (`127.0.0.1:2999`) et le client League avant et après. Les deux sont vérifiées avec le certificat racine de Riot.
- Il ne lit jamais la mémoire du jeu, n'injecte rien et ne regarde jamais l'écran.
- Il ne fait aucune requête à l'API web de Riot, et n'envoie rien à Claude, à Codex ni à personne.
- Les noms des joueurs ne sont jamais affichés, dits ni journalisés.
- La seule chose qu'il écrit dans le client est une page de runes nommée « Grand Sage », et seulement après ton « oui ».
- **Règle de conduite :** le coach fait ce que font les autres aides League. Dès que Riot interdit une fonction, le Sage la retire.

## L'activer

- Depuis le menu du Sage : « Grand Sage, menu » ▸ Coach League ▸ Activé.
- Depuis le menu de la barre de menus : ◇ ▸ Coach League ▸ Activé.
- À la voix : « Grand Sage, active le coach » (« désactive le coach » pour l'arrêter).

Les deux menus montrent les mêmes interrupteurs : activé, chaque fonction, et l'usage personnel. League doit tourner en mode **sans bordure ou fenêtré** ; en plein écran exclusif, le coach ne peut rien afficher et le dit.

## Ce qu'il fait

- **Pendant la partie.** Rappels d'objectifs, faits sur ton adversaire de voie, choix d'objets, et bilans à 10 et 20 minutes.
- **Avant la partie.** Pendant la sélection des champions et à l'écran de chargement, il affiche une petite carte et dit une phrase courte à chaque moment, seulement quand la carte est visible. La carte porte le plan d'avant-partie : la confrontation, les objets de départ, quand le champion est fort ou faible, un objectif de sbires et les choix de runes. La carte s'en va quand l'horloge de la partie tourne, ou après quatre minutes d'écran de chargement.
- **Import des runes.** Pendant que la carte propose une page de runes, dis « Grand Sage, oui » (ou « oui » quand le Sage écoute déjà), ou tape « oui » dans le champ de saisie du Sage. « ouais » et « importe les runes » marchent aussi. Le Sage écrit la page dans l'unique page qu'il possède, nommée « Grand Sage ». Il n'écrit jamais dans une autre page et n'en supprime aucune. Avec un livre de runes plein, il n'écrit rien et le dit. Interrupteur : « Import des runes ».
- **Après la partie.** Avec « Bilan d'après-partie » activé (il l'est avec le coach), une partie d'au moins cinq minutes se termine par un court bilan dans une petite fenêtre au-dessus du client. Elle ne prend jamais un clic ni le focus. Il contient un à trois points à travailler (morts, farm, vision, participation aux combats), selon des règles fixes, sans IA ; ton farm face à l'objectif du plan ; les objets du plan face au moment où tu les as eus ; ton score de vision, ta participation aux combats et ta part des dégâts de l'équipe. Le Sage ne dit qu'un signal en japonais ; le contenu est à l'écran.
- **Les points à travailler** sont gardés par champion et reviennent sur la carte de sélection quand tu choisis le même champion.

## Ce qu'il ne fait pas (aujourd'hui)

- **Les profils des joueurs sont retirés.** Les règles de Riot disent « You may not maintain a public product with a development API key » (un produit public ne peut pas tourner avec une clé de développement), et ces profils demandent une clé de développement que chaque utilisateur colle lui-même. Ils sont donc retirés de l'app publique : aucun interrupteur, aucune clé Riot à coller, aucun appel à l'API web de Riot, rien sur la carte. Le code reste dans le dépôt ; les profils ne reviendront que le jour où le Sage sera un produit enregistré chez Riot avec une clé de production. Une clé laissée dans le trousseau par une version antérieure peut encore être supprimée par ◇ ▸ Coach League ▸ Clé Riot ▸ Supprimer la clé.
- **Le plan de partie est vide.** Les lignes du plan viennent d'une table que le mainteneur construit à partir de parties classées publiques. La table livrée aujourd'hui est vide : la sélection des champions n'affiche encore aucun plan, ne propose aucune page de runes et ne dit rien. Sa carte ne peut montrer que tes points à travailler, sans phrase. Rien n'est inventé.
- **Pas encore de pourcentage de victoire.** Voir plus bas.

## Usage personnel : pourcentage de victoire (éteint)

Le niveau « usage personnel » est réservé à un usage personnel. Il est **éteint par défaut**, et l'activer affiche d'abord un avertissement : c'est une zone grise que Riot n'a pas validée, et cela peut faire courir un risque à ton compte League.

Il ajoute deux interrupteurs, affichés seulement tant que l'usage personnel est activé :

- **Pourcentage de victoire en direct :** une pastille sous l'horloge de la partie et des messages comme « 62 % ▲ 6 · Baron pris » ou « Mort n° 3 · 62 → 55 % », plus le premier pourcentage à l'écran de chargement et la courbe d'après-partie. Les poids du modèle sont provisoires tant que le mainteneur ne l'a pas entraîné, et l'application les refuse : **aucun pourcentage n'apparaît aujourd'hui**.
- **Surnombre :** le message « 5 contre 3 pendant 28 s ». Il fonctionne dès maintenant.

Le modèle est calculé sur ton Mac et entraîné hors de l'application, sur des parties classées publiques.

## Cacher, montrer, position

- Dis « Grand Sage, cache » ou « Grand Sage, montre » pendant une partie, pendant la sélection des champions, à l'écran de chargement quand la carte est là, ou quand un bilan d'après-partie est ouvert. Caché, le coach n'affiche et ne dit plus rien, d'une partie à l'autre, jusqu'à « montre ».
- Dit quand seul le bilan d'après-partie est là, « cache » ne masque que ce bilan.
- Le reste du temps, ces mots partent au Sage comme une demande ordinaire.
- La position du coach peut être déplacée (◇ ▸ Coach League ▸ Position).

## Commandes de terminal

Depuis `app/` :

| Commande | Ce qu'elle fait |
|---|---|
| `npm run coach:record` | Enregistre une partie. |
| `npm run coach:record-lcu` | Enregistre les réponses du client League. |
| `npm run coach:anonymise` / `npm run coach:anonymise-lcu` | Rendent anonymes ces enregistrements. |
| `npm run coach:matches`, puis `npm run coach:builds` | Mainteneur : construit la table de parties. |
| `npm run coach:matches`, puis `npm run coach:train` | Mainteneur : entraîne le modèle de pourcentage. |

Les enregistrements restent dans `data/coach/enregistrements/`, que git ignore ; ils contiennent les noms des joueurs tant que tu ne les rends pas anonymes. Les scripts du mainteneur demandent une clé développeur dans la variable d'environnement `RIOT_API_KEY`, jamais dans un fichier.

Détail des données : [docs/PRIVACY.fr.md, section 2](https://github.com/Naflase/Great-Sage/blob/main/docs/PRIVACY.fr.md#coach-league-of-legends-facultatif).
