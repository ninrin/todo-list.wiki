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
                <td><b> Améliorations possible </b></td>
                <td> type</td>  
                <td><b> temps/poids gagné </b></td>
            </tr>
            
               
<td> il y a beaucoup trop de format PNG, ce qui n'est pas adapté pour un site web, Les formats d'image tels que JPEG 2000, JPEG XR et WebP offrent souvent une meilleure compression et donc un gain de temps de chargement. Les images sont souvent miniatures de ce que j'ai constaté, le choix d'utiliser une bibliothèque d'images externe tel que font-awesome pourrait aussi être judicieux.</td>
<td color = 'blue'> Image </td>
<td> 0.68 </td>  
         
<tr>
 <td> Supprimez le JavaScript inutilisé pour réduire les octets consommés par l'activité du réseau, tel que les appels API ou jquery.</td>
<td> JS </td>
<td> 0.24 s </td>
</tr>

<tr> 
<td>Mettez à jour pour le protocole HTTP/2 plutôt que le HTTP/1.1, qui bénéficie de nouvelles fonctionnalités qui permettent une améliorations du temps de chargement. Il manque aussi le protocole de chiffrement SSL qui permet de sécurisé les échanges de données en https entre le serveur et le client. La version de Jquery n'est pas à jour, il y a donc 4 failles de sécurités.</td>
<td> protocole/sécurité </td>
<td> 0.37 s</td>
</tr>

<tr> 
<td>13 chaînes de demandes critiques qui sont des ressources externes (font, librairie, API...) dont leur chargement sont considérés comme à prioriser, il serait judicieux de différer leur téléchargement de manière asynchrone. ainsi que d'optimiser leur ordre pour un chargement plus rapide raccourcir la longueur du chemin critique  </td>
<td> script </td>
<td> Latence maximale du chemin critique: 1150 ms</td>
</tr>

<tr>
<td> 34 ressources n'ont pas de cache Cache TTL, le cache peut être utile pour garder ces ressources lors d'une prochaine visite et donc de considérablement augmenter le temps de chargement pour une future utilisation. </td>
<td> Gestion du cache </td>
<td>323 Kb</td>
</tr>

<tr>
<td>Il y a pas mal de problèmes de lisibilité facile a enrayer et ainsi améliorer l'expérience utilisateur ainsi que le référencement SEO, comme:
<span>1. Le problème de contraste entre l'écriture grise sur fond blanc.</span>
<span>2. Améliorer la sémantique tel que mettre un titre sur la balise <frame>, une balise <alt> avec sa description, un label associé aux éléments form.
<span>3. Bien ordonner les titres de manière décroissantes (H1, H2, H3...).</span>
<span>4. Ajouter un attribut <lang> pour aider à l'interprétation en différentes langues. </span>
<span>5. Ajouter un tag <meta name="viewport"> avec un width ou initial-scale pour optimiser le visualisation de l'application sur écran mobile.</span>
<span>6. Ajouter href avec un lien clair et fonctionnel car les moteurs de recherche les utilises pour un meilleur référencement. </span>
   </td>
<td> Accessibilité et SEO </td>
<td> Optimisation </td>
</tr>


<tr>
<td> 2 requêtes de pubs sur la page qui peuvent être accélérées, chargées plus tôt, parallélisées ou supprimer afin d'accélérer le chargement des annonces. </td>
<td> optimisation pub </td>
<td> 2.2 s </td>
</tr>
</table>

Pour rajouter, on peut aussi mettre à jour la version et minifier les codes CSS, JS, HTML pour gagner des lignes et ainsi alléger en poids les fichiers.