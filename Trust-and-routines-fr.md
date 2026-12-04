[English](Trust-and-routines) · **Français**

# Confiance et routines

Ces fonctions n'apparaissent qu'une fois la compétence correspondante possédée (voir [Compétences et croissance](Skills-and-growth-fr)). D'ici là, leurs phrases sont des demandes ordinaires.

## Page Confiance

Ouvre-la avec « Grand Sage, menu », puis « confiance ».

Trois interrupteurs, chacun désactivé par défaut :

| Interrupteur | Ce qu'il évite |
|---|---|
| Recherche libre | La confirmation avant une recherche web. |
| Lecture web libre | La confirmation avant de lire une page web. |
| Sous-agents | La confirmation avant que Claude lance un sous-agent. |

Chaque interrupteur n'apparaît que si tu possèdes sa compétence. Règle-le par le menu ou à la voix, en phrase entière : « active la recherche libre », « coupe la recherche libre » ("enable free search", "disable free search"). Sur la page Confiance, une phrase négative n'active jamais un interrupteur.

Ce que les interrupteurs ne changent jamais :

- Les commandes dangereuses, les fichiers sensibles, les chemins hors du projet et les fichiers privés de l'application restent toujours demandés ou refusés.
- La lecture de pages ne saute la question que pour une page https d'un hôte public. Jamais http, localhost, une adresse IP, un nom d'un seul mot, un nom de réseau local comme `.local`, `.lan` ou `.internal`, ni un fichier local.
- Un appel d'agent avec un paramètre inhabituel (isolation comprise) est toujours demandé. Les sous-agents tournent au premier plan, dans leur tâche.
- Les interrupteurs ne valent que pour Claude. Codex et les tâches d'auto-amélioration les ignorent.

## Routines programmées

Compétence « Maître du temps ».

| Dis | Anglais | Ce que ça fait |
|---|---|---|
| « planifie chaque lundi à 9 h, ouvre mon mail » | "schedule every Monday at 9am, open my mail" | Crée une routine. |
| « liste mes routines » | "list my routines" | Les lit à voix haute. |
| « supprime la routine 2 » | "delete the routine 2" | En supprime une, par son numéro ou sa commande. |
| « la routine 2 peut modifier » | "the routine 2 may edit" | Autorise cette routine à faire des changements. |
| « la routine 2 reste en analyse » | "the routine 2 is read-only" | Revient à l'analyse seule. |

- Chaque routine est reformulée et confirmée avant d'être enregistrée.
- Les routines sont stockées chiffrées dans `rituels.json` et tournent en Analyse par défaut.
- Même quand une routine peut modifier, le Sage te le demande quand même à chaque exécution.
- Un créneau manqué n'est pas rattrapé.
- Les routines suivent les règles de la vidéo et du muet.

## Sites observés

Compétence « Guide suprême ». Pour proposer des raccourcis, le Sage compte les sites que tu ouvres :

- le nom d'hôte seulement, en https seulement ;
- gardé 14 jours, sur ton Mac, 200 hôtes au plus ;
- ni chemin, ni requête, ni titre de page, ni contenu.

Rien n'est collecté si la compétence n'est pas possédée.

## Voir aussi

- [Premier lancement et commandes](First-launch-and-commands-fr) : le mode de confirmation.
- [Confidentialité et sécurité](Privacy-and-security-fr) : où vivent ces fichiers.
