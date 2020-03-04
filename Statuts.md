[Home](https://github.com/rambarde/rambarde/wiki) > [Phases de jeu](https://github.com/rambarde/rambarde/wiki#phases-de-jeu) > [Expéditions](https://github.com/rambarde/rambarde/wiki/Exp%C3%A9ditions) > [Combats](https://github.com/rambarde/rambarde/wiki/Combat) > [Statuts](https://github.com/rambarde/rambarde/wiki/Statuts)

## Définition

Un statut est une altération passive infligée à un [client](https://github.com/rambarde/rambarde/wiki/Clients) ou à un [monstre](https://github.com/rambarde/rambarde/wiki/Monstres) lors d'un [combat](https://github.com/rambarde/rambarde/wiki/Combat).

Les différents statuts sont de durée variable (fixe, jusqu'à guérison, jusqu'à la fin de l'[expédition](https://github.com/rambarde/rambarde/wiki/Exp%C3%A9ditions)...). Tous les statuts non permanents tick down à la fin du tour du combattant affecté (à l'exception de _Marqué_, _Grâce_, _Invisible_ et _Riposte_).

Les statuts peuvent affecter les [statistiques](https://github.com/rambarde/rambarde/wiki/Statistiques) ou le comportement des monstres et clients.

## Liste complète des statuts

<table>
    <tbody>
         <tr>
            <td><b>ID</b></td>
<td><b>Type</b></td>
            <td><b>Nom</b></td>
            <td><b>Descriptif</b></td>
            <td><b>Théodore</b></td>
            <td><b>Soin</b></td>
        </tr>
        <tr>
            <td>0</td>
<td><b>Points de vie</b></td>
            <td>Régénération</td>
            <td>La cible récupère une partie de son endurance au début de son tour.</td>
            <td>✔️</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>1</td>
<td><b>Points de vie</b></td>
            <td>Poison</td>
            <td>La cible perd une partie de son endurance au début de son tour.</td>
            <td>❌</td>
            <td>✔️</td>
        </tr>
        <tr>
            <td>2</td>
<td><b>Précision</b></td>
            <td>Déstabilisé</td>
            <td>La cible effectue ses compétences avec 30% de précision en moins. </td>
            <td>✔️</td>
            <td>✔️</td>
        </tr>
        <tr>
            <td>3</td>
<td><b>Précision & Critique</b></td>
            <td>Implacable</td>
            <td>La prochaine compétence de la cible est utilisée à 100% de précision et de chances de critiques. Si la cible est aussi affectée par un bonus aux chances de critique, celui-ci n'est pas affiché et ses effets sont écrasés par ceux d'Implacable. Cependant, il continue à se réduire naturellement comme n'importe quel bonus.</td>
            <td>✔️</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>4</td>
<td><b>Ordre de jeu</b></td>
            <td>Étourdi</td>
            <td>La cible n'agit pas à son tour de jeu (et sa roue n'avance pas d'un cran).</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>5</td>
<td><b>Ordre de jeu</b></td>
            <td>Précipitation</td>
            <td>La cible joue en premier, même si elle n'a pas été influencée par Théodore. Si plusieurs combattants sont affectés, ils jouent tous en premier selon l'ordre "Théodore de gauche à droite" puis "les autres de gauche à droite", et les autres combattants agissent selon l'ordre classique. Si Précipitation est appliqué sur un combattant déjà affecté par Traînard, celui-ci est soigné de ce dernier.</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>6</td>
<td><b>Ordre de jeu</b></td>
            <td>Traînard</td>
            <td>La cible joue en dernier, même si elle a été influencée par Théodore. Si plusieurs combattants sont affectés, d'abord les autres combattants agissent selon l'ordre classique, puis les traînards jouent selon l'ordre "Théodore de gauche à droite" suivi de "les autres de gauche à droite". Si Traînard est appliqué sur un combattant déjà affecté par Précipitation, celui-ci est soigné de ce dernier.</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>7</td>
<td><b>Roue</b></td>
            <td>Confus</td>
            <td>Au début du round, la roue de la cible tourne jusqu'à une compétence aléatoire.</td>
            <td>❌</td>
            <td>✔️</td>
        </tr>
        <tr>
            <td>8</td>
<td><b>Roue</b></td>
            <td>Imprévisible</td>
            <td>La roue de la cible est invisible.</td>
            <td>❌</td>
            <td>✔️</td>
        </tr>
        <tr>
            <td>9</td>
<td><b>Roue</b></td>
            <td>Inapte</td>
            <td>Au début du round, la roue de la cible tourne jusqu'à son incompétence.</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
 <tr>
            <td>10</td>
<td><b>Roue</b></td>
            <td>Exalté</td>
            <td>À son tour de jeu, la cible utilise sa compétence actuelle et immédiatement la suivante.</td>
            <td>✔️</td>
            <td>❌</td>
        </tr>
 <tr>
            <td>11</td>
<td><b>Roue (si incompétence)</b></td>
            <td>Discipliné</td>
            <td>La prochaine fois qu'un client devait utiliser une incompétence, sa roue avance immédiatement d'un cran et il utilise la compétence suivante.</td>
            <td>✔️</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>12</td>
<td><b>Mort (si incompétence)</b></td>
            <td>Maudit</td>
            <td>Si a son tour, la cible réalise une incompétence, elle est immédiatement épuisée.</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
<tr>
            <td>13</td>
<td><b>Mort</b></td>
            <td>Condamné</td>
            <td>Si ce statut n'est pas soigné avant la fin de son timer, la cible est immédiatement épuisée.</td>
            <td>❌</td>
            <td>✔️</td>
        </tr>
        <tr>
            <td>14</td>
<td><b>Ciblage</b></td>
            <td>Assourdi</td>
            <td>La cible n'est pas affectée par les morceaux de Théodore, qu'ils soient ciblés ou non.</td>
            <td>✔️</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>15</td>
<td><b>Ciblage</b></td>
            <td>Invisible</td>
            <td>Le combattant affecté ne peut pas être ciblé par les compétences des monstres. Le tick down s'effectue à la fin du round, et pas à la fin du tour du combattant affecté.</td>
            <td>❌</td>
            <td>✔️</td>
        </tr>
        <tr>
            <td>16</td>
<td><b>Ciblage</b></td>
            <td>Marqué</td>
            <td>La cible est toujours prise pour cible par le camp adverse. Si plusieurs combattants du même camp sont marqués, seuls ceux-ci peuvent être pris pour cible. Le tick down s'effectue à la fin du round, et pas à la fin du tour du combattant affecté.</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
        <tr>
            <td>17</td>
<td><b>Spécial</b></td>
            <td>Grâce</td>
            <td>La cible revient immédiatement à 25% de son endurance max après être épuisé. Le tick down s'effectue à la fin du round, et pas à la fin du tour du combattant affecté.</td>
            <td>✔️</td>
            <td>❌</td>
        </tr>
<tr>
            <td>18</td>
<td><b>Spécial</b></td>
            <td>Riposte</td>
            <td>À chaque fois que le combattant affecté est ciblé par une compétence d'un monstre, il contre-attaque avec la compétence [NOM] [ID]. Le tick down s'effectue à la fin du round, et pas à la fin du tour du combattant affecté.</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
</table>

## Bonus et malus

Certains morceaux ou compétences appliquent des bonus ou malus aux statistiques des combattants. En combat, ceux-ci sont représentés par une, deux ou trois flèches imbriquées selon la potence du statut, ⮝ pour un bonus et ⮟ pour un malus. L'attaque, la protection, la précision et les chances de critique d'un combattant peuvent être affectées par ces bonus / malus de potence variable. 

Si un combattant reçoit un bonus _(resp. malus)_ dans une statistique pour laquelle il possède déjà un bonus _(resp. malus)_, les deux ne se cumulent pas : il conserve uniquement le plus potent des deux. Par exemple, un client déjà affecté par Attaque ⮝⮝ qui reçoit Attaque ⮝ conserve uniquement Attaque ⮝⮝.

Si un combattant reçoit un malus _(resp. bonus)_ dans une statistique pour laquelle il possède déjà un bonus _(resp. malus)_, la potence de ce malus _(resp. bonus)_ et soustraite à celle de son bonus _(resp. malus)_. Par exemple, un client déjà affecté par Attaque ⮝⮝ qui reçoit Attaque ⮟ conserve uniquement Attaque ⮝. De la même manière, un client déjà affecté par Attaque ⮟⮟ qui reçoit Attaque ⮝⮝ perd simplement tout bonus ou malus.

Les bonus et malus d'ATQ et de CRIT tick down à la fin du tour du combattant affecté. Ceux de PROT tick down à la fin du round.

## Valeur des bonus et malus

<table>
    <tr>
        <td><b>ID</b></td>
        <td><b>Statut</b></td>
        <td><b>Effet</b></td>
    </tr>
    <tr>
        <td>0</td>
        <td>Attaque ⮝</td>
        <td>ATQ * 1.3</td>
    </tr>
    <tr>
        <td>1</td>
        <td>Attaque ⮝⮝</td>
        <td>ATQ * 1.4</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Attaque ⮝⮝⮝</td>
        <td>ATQ * 1.5</td>
    </tr>
    <tr>
        <td>3</td>
        <td>Attaque ⮟</td>
        <td>ATQ * 0.75</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Attaque ⮟⮟</td>
        <td>ATQ * 0.65</td>
    </tr>
    <tr>
        <td>5</td>
        <td>Attaque ⮟⮟⮟</td>
        <td>ATQ * 0.6</td>
    </tr>
    <tr>
        <td>6</td>
        <td>Protection ⮝</td>
        <td>PROT + 20%</td>
    </tr>
    <tr>
        <td>7</td>
        <td>Protection ⮝⮝</td>
        <td>PROT + 30%</td>
    </tr>
    <tr>
        <td>8</td>
        <td>Protection ⮝⮝⮝</td>
        <td>PROT + 35%</td>
    </tr>
    <tr>
        <td>9</td>
        <td>Protection ⮟</td>
        <td>PROT - 25%</td>
    </tr>
    <tr>
        <td>10</td>
        <td>Protection ⮟⮟</td>
        <td>PROT - 35%</td>
    </tr>
    <tr>
        <td>11</td>
        <td>Protection ⮟⮟⮟</td>
        <td>PROT - 40%</td>
    </tr>
    <tr>
        <td>12</td>
        <td>Critique ⮝</td>
        <td>CRIT + 15%</td>
    </tr>
    <tr>
        <td>13</td>
        <td>Critique ⮝⮝</td>
        <td>CRIT + 20%</td>
    </tr>
    <tr>
        <td>14</td>
        <td>Critique ⮝⮝⮝</td>
        <td>CRIT + 25%</td>
    </tr>
</table>