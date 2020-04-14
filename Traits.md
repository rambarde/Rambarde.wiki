[Home](https://github.com/rambarde/rambarde/wiki) > [Personnages](https://github.com/rambarde/rambarde/wiki#personnages) > [Clients](https://github.com/rambarde/rambarde/wiki/Clients) > [Traits](https://github.com/rambarde/rambarde/wiki/Traits)
## Définition
Chaque [client](https://github.com/rambarde/rambarde/wiki/Clients) se voit attribuer un, et un seul, trait de personnalité lors de sa création. 

Un trait représente un effet passif qui peut être positif ou négatif. Un client ne peut pas changer son trait.

## Liste des traits

<table>
    <tr>
        <td><b>ID</b></td>
        <td><b>Nom</b></td>
<td><b>Flavor</b></td>
        <td><b>Effet</b></td>
    </tr>
    <tr>
        <td>0</td>
        <td>Tricheur</td>
<td>"Non je n’suis pas mort ! Il ne m’a pas touché !"</td>
        <td>Reçoit <i>Grâce P~</i> au début de l’expédition. Gain d’or -15%.</td>
    </tr>
    <tr>
        <td>1</td>
        <td>Touche-à-tout</td>
<td>“Ma maman m’a toujours dit que j’étais meilleur que les autres.”</td>
        <td>ATQ +5% ; PROT +5% ; CRIT +5% ; END +5%</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Prudent</td>
<td>Sait que les coups sont compris dans le contrat.</td>
        <td>PROT +10% ; ATQ -10%</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Rusé</td>
<td>Pas très costaud, mais a plus d’un tour dans son sac.</td>
        <td>CRIT +10% ; ATQ -10%</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Muse</td>
<td>Sa beauté légèrement supérieure à la moyenne compense son important manque de neurones.</td>
        <td>Tant que la muse est dans l’équipe, tous les gains d’inspiration de Théodore augmentent de 10%.</td>
    </tr>
    <tr>
        <td>5</td>
        <td>Bruyant</td>
<td>“COMMENT ÇA JE FAIS TROP DE BRUIT ?!”</td>
        <td>Au début de chaque combat, reçoit <i>Marqué 1</i>.</td>
    </tr>
 <tr>
        <td>6</td>
        <td>Impatient</td>
<td>“Dégagez de mon chemin, j’ai pas que ça à faire.”</td>
        <td>Au début de chaque combat, a 50% de recevoir <i>Implacable 1</i>.</td>
    </tr>
 <tr>
        <td>7</td>
        <td>Sadique</td>
<td>“C’est ici qu’on peut taper les gens sans avoir de problème ?”</td>
        <td>À chaque attaque réussie, regagne 5% d'END.</td>
    </tr>
  <tr>
        <td>8</td>
        <td>Vengeur</td>
<td>N’aime pas qu’on touche à ses camarades.</td>
        <td>Si un client s’épuise, ATQ ⮝⮝⮝ + PROT ⮝⮝⮝ + CRIT ⮝⮝⮝</td>
    </tr>
<tr>
        <td>9</td>
        <td>Dur de la feuille</td>
<td>“Qu’est-ce qu’il dit ?”</td>
        <td>À chaque tour, a 15% de chances d'être <i>Assourdi 1</i>.</td>
    </tr>
  <tr>
        <td>10</td>
        <td>Balance</td>
<td>“Si tu me touches, je vais le dire.”</td>
        <td>À chaque fois que ce client est blessé par un monstre, ce dernier a 20% de chance de recevoir <i>Marqué 2</i>.</td>
    </tr>
  <tr>
        <td>11</td>
        <td>Pleurnicheur</td>
<td>“Allez-y sans moi, je ne suis qu’un fardeau pour le groupe.”</td>
        <td>A une PROT (hors armure) de -10% mais chaque fois qu’il est blessé, ses alliés ont 20% de chances de recevoir ATQ ⮝⮝</td>
    </tr>
    <tr>
        <td>12</td>
        <td>Discipline naturelle</td>
<td>Avec des clients comme ça, plus besoin de superviseur.</td>
        <td>Lorsqu'il tombe sur son incompétence, a 35% de chances de passer directement à la compétence suivante.</td>
    </tr>
    <tr>
        <td>13</td>
        <td>Esprit de meute </td>
<td>“L’esprit d’équipe jusqu’au bout !”</td>
        <td>Chaque fois qu’un allié subit un malus ou reçoit un bonus, ce client a 10% de chance de le recevoir aussi.</td>
    </tr>
</table>

## Envies
Les envies peuvent remplacer un trait. Un client a donc soit un trait, soit une envie.

Une envie représente un objectif secondaire. Si l'objectif est accompli, le joueur reçoit un bonus d'[or](https://github.com/rambarde/rambarde/wiki/Or) de la part de ce client à la fin de l'expédition.
## Liste des envies
<table>
    <tr>
        <td><b>ID</b></td>
        <td><b>Nom</b></td>
<td><b>Flavor</b></td>
        <td><b>Effet</b></td>
    </tr>
    <tr>
        <td>14</td>
        <td>Massacreur</td>
<td>“Je veux du sang. Beaucoup de sang.”</td>
        <td>Envie : Veut porter le coup de grâce à X ennemis ou plus. ACCOMPLIR CETTE ENVIE OCTROIE UN BONUS D’OR.</td>
    </tr>
    <tr>
        <td>15</td>
        <td>Martyr</td>
<td>“Souvenez-vous de moi comme le héros qui nous a fait gagner.”</td>
        <td>Envie : Veut que l’expédition soit une réussite en s’étant épuisé au cours de celle-ci. ACCOMPLIR CETTE ENVIE OCTROIE UN BONUS D’OR.</td>
    </tr>
    <tr>
        <td>16</td>
        <td>Egoïste</td>
<td>“Comment ça “c’est un jeu d’équipe” ?”</td>
        <td>Envie : Veut finir l’expédition seul. ACCOMPLIR CETTE ENVIE OCTROIE UN BONUS D’OR.</td>
    </tr>
    <tr>
        <td>17</td>
        <td>Fan</td>
<td>“J’adore ce que vous faites !”</td>
        <td>Envie : Veut que Théodore utilise au moins deux fois son morceau de Transe. ACCOMPLIR CETTE ENVIE OCTROIE UN BONUS D’OR.</td>
    </tr>
    <tr>
        <td>18</td>
        <td>Exigeant</td>
<td>“Je compte sur vous.”</td>
        <td>Envie : Ne veut faire aucune incompétence. ACCOMPLIR CETTE ENVIE OCTROIE UN BONUS D’OR.</td>
    </tr>
    <tr>
        <td>19</td>
        <td>Puriste</td>
<td>“Vous êtes là pour nous superviser, pas pour nous aider.”</td>
        <td>Envie : Veut que Théodore n’utilise aucun morceau de Transe. ACCOMPLIR CETTE ENVIE OCTROIE UN BONUS D’OR.</td>
    </tr>
 <tr>
        <td>20</td>
        <td>Pacifiste</td>
<td>“Faites l’amour, pas trop la guerre.”</td>
        <td>Envie : Veut porter le coup de grâce à moins de X ennemis. ACCOMPLIR CETTE ENVIE OCTROIE UN BONUS D’OR.</td>
    </tr>
</table>