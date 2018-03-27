Sur cette page, l’ensemble des étapes à suivre seront détaillé, à l'aide d'exemple, afin de de pondérer les critères qui seront utilisés pour mettre des valeurs de pixels dans la matrice de potentialité. Pour ce faire, l'utilisation d'une méthode de comparaison par paires sera utilisé. Dans ce cas-ci, la méthode retenue est AHP. AHP se décompose en trois grandes étapes, soit l'évaluation de chacun des critères, la normalisation du poids des critères et la vérification de la cohérence du poids des critères. <br><br>
1.0 **Évaluation de chacun des critères** <br>
Le principe ici est d'insérer dans un tableau, **la matrice originale**, l'ensemble des critères sur l'axe des x et l'axe des y, comme présenté ici.<br>
![](https://image.ibb.co/h6unZR/g33.png) <br>
>Matrice originale <br>
 
Dans cette exemple, neuf critères ont été choisit pour déterminer les meilleurs zones de sentiers pédestres.
Une fois la matrice complétée, il faut définir les priorités pour chacun des critères. Afin de rendre cette tâche plus facile, il existe une **matrice des priorités** indiquant le degré d'importance qu'un critère peut avoir face d'un autre

![](https://image.ibb.co/g9XPQS/Matrice_Priorite.png)
>Matrice des priorités<br>

Avec l’aide de cette matrice, il est maintenant possible de faire la comparaison entre les paires. Pour ce faire, la matrice originale doit être complétée. 

![](https://image.ibb.co/dL0m5S/Matrice_Originale_Complete.png)
>Matrice originale complétée<br>

Cette matrice sert à évaluer les critères entre eux, qui servira à leur donner un poids pondéré. Cette matrice se remplit en comparant les critères dans les rangées avec les critères dans les colonnes. Afin de bien cerner la façon de procéder, voici quelques exemples. 
* Comparons le **sol bien drainé** (rangée) avec le **sol bien drainé** (colonne). Comme on peut le voir dans la matrice originale complété, leur importance est égale, car il s’agit du même critère. Il en est de même pour l’entièreté de la diagonale (les cases grises dans la matrice).
* Si l’on compare le **sol bien drainé** (rangée) avec le **sol mal drainé** (colonne), une valeur de 3 a été appliquée, car il faut accorder plus d’importance à un sol bien drainé qu’à un sol mal drainé.
*  Il faut faire de même pour chaque case du tableau au-dessus de la diagonale (les cases vertes). Les valeurs en dessous de la diagonale sont en fait la réflexion des valeurs au-dessus. Par exemple, le **sol mal drainé** (rangée) face au **sol bien drainé** (colonne) est un tiers (1/3), car le contraire a été évalué à trois. Pour que cette matrice soit complète, il ne reste plus qu’à faire le **total** des colonnes (la dernière ligne de la matrice).
