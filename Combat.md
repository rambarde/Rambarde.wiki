[Home](https://github.com/rambarde/rambarde/wiki) > [Phases de jeu](https://github.com/rambarde/rambarde/wiki#phases-de-jeu) > [Expéditions](https://github.com/rambarde/rambarde/wiki/Exp%C3%A9ditions) > [Combat](https://github.com/rambarde/rambarde/wiki/Combat)
## Définition

Les combats font partie intégrante du jeu. Ils opposent les [clients](https://github.com/rambarde/rambarde/wiki/Clients) aux [monstres](https://github.com/rambarde/rambarde/wiki/Monstres). Ils se jouent au tour par tour.

[Théodore](https://github.com/rambarde/rambarde/wiki/Th%C3%A9odore) est en retrait. Il influe sur les combats de manière indirecte.

Dans un combat, nous distinguons 3 phases. L'ensemble des 3 phases est appelé un tour de jeu.
* Phase composition
* Phase jeu de rythme
* Phase résolution

## Conditions de victoire et de défaite
Les clients gagnent si l'endurance ("points de vie") de chaque monstre tombe à 0. Ils progressent dans l'[expédition](https://github.com/rambarde/rambarde/wiki/Exp%C3%A9ditions). S'il s'agissait du dernier combat, l'expédition est gagnée et les récompenses sont importantes.

Les monstres gagnent si l'endurance de chaque client tombe à 0. L'expédition est perdue, les clients ne sont pas satisfaits et les gains sont très limités.

Un monstre dont l'endurance tombe à 0 est retiré du combat.

Un client dont l'endurance tombe à 0 est retiré de l'expédition.

## Toutes phases confondues
La scène de combat est affichée (les clients à gauche, face aux monstres à droite).

La barre d'endurance (de points de vie) est affichée en dessous de chaque combattant. 

La [roue des compétences](https://github.com/rambarde/rambarde/wiki/Roue-des-comp%C3%A9tences) de chaque client et monstre est affichée. Elle indique quelle [compétence](https://github.com/rambarde/rambarde/wiki/Comp%C3%A9tences) va être utilisée par chacun des combattants à la fin du tour. 

Les clients et monstres peuvent subir et/ou infliger des [statuts](https://github.com/rambarde/rambarde/wiki/Statuts), également affichés.

Théodore est affiché en arrière-plan.

## Phase composition
Au cours de cette phase, le joueur choisit quels [morceaux](https://github.com/rambarde/rambarde/wiki/Morceaux) il souhaite jouer et dans quel ordre. Ces choix s'effectuent via un menu déroulant apparaissant en bas de l'écran. Ce menu comprend 2 volets, le joueur peut switcher librement entre ces volets.

Quand il est prêt, le joueur appuie sur un bouton de validation. On passe alors à la prochaine phase. Il y a un popup si on clique sur validation sans avoir joué de morceau “Voulez-vous vraiment passer un tour sans jouer de morceau?”.

### Volet morceaux

C'est ici que le joueur choisit quel(s) morceau(x) il souhaite jouer et dans quel ordre. Il peut choisir parmi les morceaux innés (effets simples, généralistes) et les morceaux des [instruments](https://github.com/rambarde/rambarde/wiki/Instruments) équipés (effets spécialisés, puissants). Il ne pourra utiliser les morceaux que de l'un des deux instruments équipés au cours du tour. 

Une ressource essentielle pendant le choix des morceaux est l'[inspiration](https://github.com/rambarde/rambarde/wiki/Inspiration).

Le joueur a accès à une timeline sur lesquels il peut drag’n’drop les morceaux et les réarranger : cela correspond aux morceaux qu’il va utiliser. Quand il drag’n’drop un morceau sur cette timeline, il clique ensuite sur la cible de ce morceau sur la scène de combat (_exemple : pour redonner 5 PV à l’archer, on drag’n’drop la compétence de soin dans la timeline, puis on clique sur l’archer_). Le nombre de slots de cette timeline représente le nombre de morceaux que le joueur va pouvoir jouer ce tour-ci.

Utiliser un morceau ne réalise pas tout de suite son effet. Il ajoute d’abord sa mélodie à la [partition](https://github.com/rambarde/rambarde/wiki/Partition). On dit donc que chaque morceau “coûte” de la place sur la partition. 

[Comment fonctionne le volet morceaux en vidéo (00:27)](https://www.youtube.com/watch?v=DaNjhMuh0Yc&feature=youtu.be)

### Volet Partition
Le joueur peut prévisualiser la partition qui va devoir être jouée à la prochaine phase. Il peut la faire défiler.

Mockup :
![Mockup de la scène de combat](https://imagizer.imageshack.com/img922/7420/HRyWQc.jpg)

## Phase jeu de rythme

Le joueur joue la partition complète générée au cours de la phase précédente (succession de mélodies selon les morceaux qu’il décide de jouer). Si le joueur a décidé de ne jouer aucun morceau, cette phase est ignorée et on passe tout de suite à la phase résolution.

Le joueur doit appuyer, en rythme, sur les touches correspondant à la mélodie générée. A l’aide de 4 touches sur le clavier, le joueur joue la partition de 4 lignes (jeu de rythme, guitar hero like mais à l’horizontale). <br>
_Note : C’est la partition qui est en mouvement et non le métronome, qui reste immobile. Le joueur doit appuyer sur les bonnes touches lorsque les notes arrivent dans le métronome (zone de tolérance)._

Chaque fin de morceau est représentée sur la partition par une barre verticale. A la fin de chaque morceau, il y a un feedback en fonction du nombre d’erreurs réalisées pendant le morceau : 
* 1/2 erreurs ou - : Feedback d’effet “positif” sur la partition (visuel et sonore). Également un court effet de projecteur sur le personnage affecté par ce morceau sur la scène de combat. Également un feeback constant qui restera sur le personnage jusqu’à ce que celui-ci attaque. _Exemple : particules, aura_.
* Plus d'erreurs : Feedback d’effet “négatif” sur la partition (visuel et sonore). 

Si le joueur joue l'intégralité de sa partition (tous les morceaux) sans faire une seule erreur, c'est une réussite critique : Théodore obtient un bonus d'Inspiration pour chaque morceau T1 joué, et un bonus de Transe pour chaque T2 et T3. Feedback "très positif" supplémentaire.

Seuls les morceaux joués avec très peu d'erreurs verront leur effet se réaliser.

[Comment fonctionne la phase jeu de rythme en vidéo (00:17)](https://www.youtube.com/watch?v=FiDq-nC0UtY)

## Phase résolution
Pendant la phase de résolution, le joueur ne fait rien.

Tous les clients et monstres affectés par un morceau attaquent dans l'ordre où ils ont été affectés.

Puis, tous les clients n’ayant pas encore attaqué attaquent (de gauche à droite).

Puis, tous les monstres n’ayant pas encore attaqué attaquent (de gauche à droite).

A la fin de cette phase, les roues de compétences de chaque combattant avancent d’un cran.
