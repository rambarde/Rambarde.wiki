[Home](https://github.com/rambarde/rambarde/wiki) > [Équipements et items](https://github.com/rambarde/rambarde/wiki#%C3%89quipement-et-items) > [Or](https://github.com/rambarde/rambarde/wiki/Or)

## Définition
L'or est la ressource principale du jeu.

## Acquisition

### Récompense de fin d'expédition

Chaque [client](https://github.com/rambarde/rambarde/wiki/Clients) récompense [Théodore](https://github.com/rambarde/rambarde/wiki/Th%C3%A9odore) à la fin d'une [expédition](https://github.com/rambarde/rambarde/wiki/Exp%C3%A9ditions) en fonction de leur réussite, du [parcours](https://github.com/rambarde/rambarde/wiki/Parcours) et de son niveau. Les récompenses pour chaque client qui n'est pas épuisé lorsque l'expédition est réussie sont : 
* Haut Bois (niveau 1) : 400 par client
* Haut Bois (niveau 2) : 600 par client
* La Ballade Nocturne (niveau 1) : 700 par client
* La Ballade Nocturne (niveau 2) : 1050 par client

Si un client s'épuise au cours de l'expédition, il ne donne qu'une partie de cette somme, proportionnellement à son propre avancement : récompense * (combat au cours duquel il s'épuise / nb de combats total). Par exemple, un client qui épuise au cours du 3e combat lors d'une expédition du Haut Bois niveau 1 qui en comporte 4, donnera 400*(3/4) = 300 or.

Si l'expédition est un échec (si **tous** les clients sont épuisés), chaque client ne donnera que la moitié de son paiement.

### Chemins alternatifs

Si le joueur prend un ou plusieurs chemins alternatifs (plus difficiles) au cours de l'expédition, le paiement de base de chaque client est modifié en fonction du parcours et du nombre de combats compris dans le chemin : 

Pour le Haut Bois : 
* Un combat : +100
* Deux combats : +200
* Trois combats : +300

Pour La Ballade Nocturne : 
* Un combat : +200
* Deux combats : +300
* Trois combats : +500

### Pourboire
Les clients peuvent arriver avec une envie particulière. Si cette envie est accomplie pendant l'expédition, celui-ci paye un pourboire en plus du prix initial de l'expédition, dont la valeur dépend du parcours et de son niveau : 
* Haut Bois (niveau 1) : 300 or
* Haut Bois (niveau 2) : 450 or
* La Ballade Nocturne (niveau 1) : 550 or
* La Ballade Nocturne (niveau 2) : 700 or

Si l'expédition est un échec et qu'une envie est respectée, le joueur ne reçoit que la moitié de la récompense.

### Évènements aléatoires
Certains [évènements aléatoires](https://github.com/rambarde/rambarde/wiki/%C3%89v%C3%A8nements-al%C3%A9atoires) apportent une récompense supplémentaire à la fin de l'expédition, indépendamment de la progression de chaque client, ou de la réussite ou non de l'expédition.

On différencie récompenses immédiates et paiements supplémentaires. Dans le premier cas, certains évènements (comme "Le marchand ambulant") provoquent un gain ou une perte d'or qui s'applique immédiatement (sur les réserves d'or de la Guilde). Ce gain ou cette perte est notée dans l'écran de récompenses en fin d'expédition. Dans le deuxième cas, certains évènements (comme "Les brigands malveillants") augmentent ou réduisent la somme d'or qu'un ou plusieurs clients donneront à la fin de l'expédition. Ce bonus ou ce malus ne s'applique qu'après le calcul de la récompense "de base" (après division en cas d'épuisement ou d'échec) sur les récompenses d'un client. Un client donne toujours au minimum 0 or.

### Ordre de calcul

En résumé, pour calculer la récompense de chaque client : 

( ( ( (récompense de base + embranchements) * progression si épuisé) + envie) / échec) + évènements

* Récompense de base : dépend du parcours et du niveau de l'expédition
* Embranchements : bonus pour chaque chemin alternatif, dépend du parcours et de la longueur du chemin
* Progression si épuisé : si le client est épuisé au cours de l'expédition, diminution de son paiement en fonction du nombre de combats auquel il a participé
* Envie : si le client avait une envie et qu'elle a été respecté, bonus à son paiement, dépend du parcours et du niveau de l'expédition
* Échec : si l'expédition se solde par un échec, les paiements de tous les clients sont divisés par deux
* Évènements : si le joueur a été confronté à un ou plusieurs évènements aléatoires augmentant ou réduisant le paiement d'un ou plusieurs clients (un paiement ne peut jamais descendre en dessous de zéro)

## Utilisation

### Achat d'équipement
Il est possible d'acheter de l'équipement ([armes](https://github.com/rambarde/rambarde/wiki/Armes), [armures](https://github.com/rambarde/rambarde/wiki/Armures) et [instruments](https://github.com/rambarde/rambarde/wiki/Instruments)) : 
* Armes / Armures T1 : 250 or
* Armes / Armures T2 : 600 or
* Armes / Armures T3 : 1500 or
* Instruments : 1000 or

Chaque arme et armure ne peut être achetée que trois fois au maximum. Chaque instrument ne peut être acheté qu'une seule fois.

### Amélioration des parcours
Chaque parcours peut être [amélioré](https://github.com/rambarde/rambarde/wiki/Exp%C3%A9ditions#am%C3%A9lioration-des-parcours) au niveau 2 : 
* Haut Bois niveau 2 : 2000 or
* La Ballade Nocturne niveau 2 : 6000 or


## Phase de "tutoriel"

Le joueur est guidé lors de ses premières minutes de jeu, où il devra réaliser une expédition dans le Haut Bois de "niveau 0" (scriptée). Il commence avec 300 or, remporte 1200 or à l'issue de la première expédition, et améliore le Haut Bois au niveau 1 pour 1000 or. Le joueur commence donc à jouer librement avec 500 or.