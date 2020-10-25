<b> Audit de performance du site </b>

L'outil utilisé sera la console de google chrome, notamment la partie "network" et "lighthouse"

Voici les résultats:
![](https://github.com/ninrin/todo-list/blob/master/img/network.png)
![](https://github.com/ninrin/todo-list/blob/master/img/performance_todoMe.png) 
![](https://github.com/ninrin/todo-list/blob/master/img/todo-app_network.png)
![](https://github.com/ninrin/todo-list/blob/master/img/todo-app_performance.png)


1/ temps de chargement de 3.67, beaucoup plus que les 3s recommandé pour une bonne expérience utilisateur
2/ 

   <table>
            <tr>
                <td> </td>
                <td> Transferred:</td>
                <td> Transfer time:</td>
                <td> DOM loads: </td>
                <td> Page loads in:</td>
                <td> JS memory heap: </td>
            </tr>
            <tr>
                <td> todo list app</td>
                <td>46.7 kb</td>
                <td>27 ms</td>
                <td>34 ms</td>
                <td>39 ms</td>
                <td>1.4 Mb - 1.7 Mb</td>
            </tr>
            <tr>
                <td> todo-list me</td>
                <td>1.9 MB</td>
                <td>4.86s</td>
                <td>1.33s</td>
                <td>3.67s</td>
                <td>6.4 Mb - 14.2 Mb</td>
            </tr>
        </table>

<h1> comparatif en taille/poids des deux applications </h1>

![](https://github.com/ninrin/todo-list/blob/master/img/comparatif_poids.png)

On peut voir que notre site concurrent demande beaucoup plus de ressources dans tout les domaines à l'exception des fichiers CSS.


<h1> amélioration possible </h1>

 <table>
            <tr>
                <td><b> temps/poids gagné </b></td>
                <td> performance</td>  
                <td><b> temps/poids gagné </b></td>
                <td> accessibilité</td>
                <td><b> temps/poids gagné </b></td>
                <td> meilleur pratique </td>
            </tr>
            <tr>
                <td> 
* Supprimez le JavaScript inutilisé pour réduire les octets consommés par l'activité du réseau, tel que les appels API ou jquery. (
* 




</td>
                <td>46.7 kb</td>
                <td>27 ms</td>
 
            </tr>

</table>