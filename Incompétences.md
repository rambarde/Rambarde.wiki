[Home](https://github.com/rambarde/rambarde/wiki) > [Personnages](https://github.com/rambarde/rambarde/wiki#personnages) > [Clients](https://github.com/rambarde/rambarde/wiki/Clients) > [Incompétences](https://github.com/rambarde/rambarde/wiki/Incomp%C3%A9tences)
## Définition

Une incompétence est une case sur la [roue des compétences](https://github.com/rambarde/rambarde/wiki/Roue-des-comp%C3%A9tences) des [clients](https://github.com/rambarde/rambarde/wiki/Clients). Elle est représentée par un ☠️. Quand un client tombe sur cette compétence, un malus est choisi aléatoirement parmi la liste ci-dessous.

Les [monstres](https://github.com/rambarde/rambarde/wiki/Monstres) n'ont pas d'incompétence.

Idée visuelle : 
![Schéma incompétence](http://imageshack.com/a/img924/6831/tlrBDJ.png)

## Incompétences communes

Tous les clients, quelle que soit leur classe, peuvent utiliser une de ces incompétences. Toutes les incompétences sont utilisées avec PREC 100% et CRIT 0%, indépendamment des bonus / malus et statuts des clients.

<table>
    <tr>
        <td><b>ID</b></td>
        <td><b>Nom</b></td>
        <td><b>Flavor</b></td>
        <td><b>Effet</b></td>
    </tr>
    <tr>
        <td>0</td>
        <td>Éternuement</td>
        <td>“Atchoum”</td>
        <td>Aucun effet</td>
    </tr>
    <tr>
        <td>1</td>
        <td>Tête en l’air</td>
        <td>“Ah, c’était mon tour là ?”</td>
        <td>Aucun effet</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Rattrapage de justesse</td>
        <td>“C’est pas passé loin...” </td>
        <td>ATQ 100% ; un ennemi</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Erreur bête </td>
        <td>“Fichtre !” </td>
        <td>ATQ 150% ; soi-même</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Ligaments croisés </td>
        <td>*Bruits de douleur*</td>
        <td>ATQ 50% + ATQ ⮟⮟ + PROT ⮟⮟ ; soi-même</td>
    </tr>
    <tr>
        <td>5</td>
        <td>Hésitation </td>
        <td>“J’le sens pas trop là…” </td>
        <td><i>Inapte 1</i> ; soi-même</td>
    </tr>
    <tr>
        <td>6</td>
        <td>Peur bleue </td>
        <td>“Mais… Ce sont de vrais monstres ?!” </td>
        <td><i>Déstabilisé 5</i> ; soi-même</td>
    </tr>
    <tr>
        <td>7</td>
        <td>Acouphène </td>
        <td>“Quoi ? J’entends plus rien !” </td>
        <td><i>Assourdi 3</i> ; soi-même</td>
    </tr>
</table>

## Incompétences de classe

Chaque client possède deux incompétences possibles supplémentaires selon sa classe.

<table>
    <tr>
        <td><b>ID</b></td>
        <td><b>Classe</b></td>
        <td><b>Nom</b></td>
        <td><b>Flavor</b></td>
        <td><b>Effet</b></td>
    </tr>
    <tr>
        <td>8</td>
        <td>Paladin</td>
        <td>Gonflé à bloc</td>
        <td>“Vous ne passerez pas !” </td>
        <td>Soin 20 + PROT ⮝⮝⮝ ; soi-même</td>
    </tr>
    <tr>
        <td>9</td>
        <td>Paladin</td>
        <td>Dégonflé </td>
        <td>“Vous pouvez le frapper lui plutôt ?” </td>
        <td>PROT ⮟⮟⮟ ; soi-même + <i>Marqué 2</i> ; un autre client</td>
    </tr>
    <tr>
        <td>10</td>
        <td>Capitaine</td>
        <td>Discours de maître </td>
        <td>“Mes amis, c’est aujourd’hui que nous entrons dans l’Histoire !”</td>
        <td>ATQ ⮝⮝ + PROT ⮝⮝ ; tous les clients</td>
    </tr>
    <tr>
        <td>11</td>
        <td>Capitaine</td>
        <td>Discours pas super </td>
        <td>“Ok c’est mal barré mais ça va aller hein” </td>
        <td>PROT ⮟⮟ ; tous les clients</td>
    </tr>
    <tr>
        <td>12</td>
        <td>Duelliste</td>
        <td>Prise de confiance </td>
        <td>“Laissez-moi faire.”</td>
        <td> ATQ ⮝⮝⮝ + CRIT ⮝⮝⮝ ; soi-même</td>
    </tr>
    <tr>
        <td>13</td>
        <td>Duelliste</td>
        <td>Excès de confiance </td>
        <td>“Eh regardez, les yeux fermés !”</td>
        <td>ATQ 150% ; un autre client</td>
    </tr>
    <tr>
        <td>14</td>
        <td>Roublard</td>
        <td>Assassin enthousiaste</td>
        <td>“Celui-là, je me le fais !”</td>
        <td>ATQ 180% ; un ennemi</td>
    </tr>
    <tr>
        <td>15</td>
        <td>Roublard</td>
        <td>Assassin égoïste</td>
        <td>“Je me débrouille très bien sans vous.”</td>
        <td><i>Confus 3</i> + <i>Imprévisible 3</i> ; soi-même</td>
    </tr>
    <tr>
        <td>16</td>
        <td>Astromancien</td>
        <td>Astres alignés </td>
        <td>“Ah ben ça tombe bien” </td>
        <td>Soin 15 ; tous les clients</td>
    </tr>
    <tr>
        <td>17</td>
        <td>Astromancien</td>
        <td>Ciel voilé </td>
        <td>“C’est pas moi c’est les cartes”</td>
        <td>Soigne tous les statuts positifs (<i>Régénération, Implacable, Précipitation, Exalté, Discipliné, Invisible, Grâce</i>) ; tous les clients</td>
    </tr>
    <tr>
        <td>18</td>
        <td>Élémentaliste</td>
        <td>Supernova</td>
        <td>“Baboom !” </td>
        <td>ATQ 100% ; tous les ennemis</td>
    </tr>
    <tr>
        <td>19</td>
        <td>Élémentaliste</td>
        <td>Explosion précoce</td>
        <td>“Oups” </td>
        <td>ATQ 80% ; tous les clients</td>
    </tr>
</table>