Sur cette page, l’ensemble des étapes à suivre seront détaillé, à l'aide d'exemple, afin de de pondérer les critères qui seront utilisés pour mettre des valeurs de pixels dans la matrice de potentialité. Pour ce faire, l'utilisation d'une méthode de comparaison par paires sera utilisé. Dans ce cas-ci, la méthode retenue est AHP. AHP se décompose en trois grandes étapes, soit l'évaluation de chacun des critères, la normalisation du poids des critères et la vérification de la cohérence du poids des critères. <br><br>
# 1.0 **Évaluation de chacun des critères** <br>
Le principe ici est d'insérer dans un tableau, **la matrice originale**, l'ensemble des critères sur l'axe des x et l'axe des y, comme présenté ici.<br>
![](https://i.imgur.com/01AO1Ah.png) <br>
>Matrice originale [Zoom sur l'image](https://i.imgur.com/01AO1Ah.png)<br>
 
Dans cette exemple, neuf critères ont été choisit pour déterminer les meilleurs zones de sentiers pédestres.
Une fois la matrice complétée, il faut définir les priorités pour chacun des critères. Afin de rendre cette tâche plus facile, il existe une **matrice des priorités** indiquant le degré d'importance qu'un critère peut avoir face d'un autre

![](https://image.ibb.co/g9XPQS/Matrice_Priorite.png)
>Matrice des priorités<br>

Avec l’aide de cette matrice, il est maintenant possible de faire la comparaison entre les paires. Pour ce faire, la matrice originale doit être complétée. 

![](https://i.imgur.com/U6ddZCD.png)
>Matrice originale complétée [Zoom sur l'image](https://i.imgur.com/U6ddZCD.png)<br>

Cette matrice sert à évaluer les critères entre eux, qui servira à leur donner un poids pondéré. Cette matrice se remplit en comparant les critères dans les rangées avec les critères dans les colonnes. Afin de bien cerner la façon de procéder, voici quelques exemples. 
* Comparons la **pente favorable** (rangée) avec la **pente favorable** (colonne). Comme on peut le voir dans la matrice originale complété, leur importance est égale, car il s’agit du même critère. Il en est de même pour l’entièreté de la diagonale (les cases grises dans la matrice).
* Si l’on compare la **pente favorable** (rangée) avec la **pente semi favorable** (colonne), une valeur de 4 a été appliquée, car il faut accorder plus d’importance à la pente favorable qu’à une pente semi favorable.
*  Il faut faire de même pour chaque case du tableau au-dessus de la diagonale (les cases blanches). Les valeurs en dessous de la diagonale sont en fait la réflexion des valeurs au-dessus. Par exemple, la **pente semi favorable**  (rangée) face à la **pente favorable** (colonne) est un tiers (1/4), car le contraire a été évalué à quatre. Pour que cette matrice soit complète, il ne reste plus qu’à faire le **total** des colonnes (la dernière rangée de la matrice).<br><br>

La première étape est maintenant complétée, il faut donc normaliser les poids.

# 2.0 **Normalisation du poids des critères** <br>

La matrice normalisée a pour objectif de déterminer le poids réel des critères définis plus tôt ainsi que l’indice lambda qui va servir à déterminer si la pondération de la matrice originale est cohérente. Pour ce faire, une multitude d’étapes structurées doivent être réalisées afin de bien la compléter.<br>
![](https://i.imgur.com/CPrBUfK.png)
>Matrice normalisée [Zoom sur l'image](https://i.imgur.com/CPrBUfK.png)

* Pour pondérer les critères, il suffit de prendre la valeur indiquée dans la matrice originale et de la diviser par son total. Dans ce cas-ci, la valeur pondérée de la pente favorable face à la pente favorable est obtenue en divisant sa valeur (1) par le total de la colonne (3,07) donc (1 / 3,07 = 0,33).
* Une fois que l’ensemble des critères a été pondéré, la prochaine étape consiste à faire la **sommation des rangées (Somme des rangs)**. Donc, pour le critère de la pente favorable, le résultat est obtenu en additionnant les neuf valeurs de la rangée de la pente favorable (0,33 + 0,31 + 0,22 + 0,39 + 0,36 + 0,19 + 0,31 + 0,25 + 0,31 = 2,67). 
* Par la suite, le **nombre de critères** doit être inscrit au tableau. Pour ce faire, il faut diviser 1 par le nombre de critère. Dans ce cas-ci, neuf critères sont présents, donc un neuvième (1 / 9 = 0,11) doit être inscrit à l'entièreté de la colonne.
* Afin d'obtenir la valeur du poids de chacun des critères, il faut multiplier la **somme des rangs** par le **nombre de critères**. Par exemple, le poids du critère de la **pente favorable** est calculé ainsi (2,67 x 0,11)<br>

Le paramètre LamdaMax est un paramètre afin de vérifier la cohérence de la pondération, ce qui nous emmène à la prochaine étape.

# **3.0 Vérification de la cohérence du poids des critères** <br>

Cette étape est cruciale pour s'assurer que les pondérations mises à l'étape 1 sont cohérentes. Il faut donc procéder à une suite de calcul afin de la vérifier. La première étape consiste à calculer la valeur **Lambda max** qui représente si la pondération est équitable. S'il s'avère négatif, cela aurait comme effet de mettre en valeur seulement un certain nombre de critères et non l’ensemble. <br>
* Pour ce faire, il faut multiplier le poids du critère (étape 2) par sa valeur totale dans la **matrice originale** (étape 1). Par exemple, pour la **pente favorable**, le résultat est calculé en réalisant cette équation (0,30 × 3,07).<br>
* La prochaine étape consiste à faire la sommation de l'ensemble de colonne Lambda max (0,91 + 1,11 + 0,94 + 1,04 + 1,11 + 0,90 + 1,11 + 1,07 + 1,11 = 9,30)

Une fois que la valeur du Lambda max totale est connu, la cohérence de la matrice doit être calculée avec l'équation suivante <br>
`CR = CI / RCI` <br>
où <br>
* CR représente le ratio de cohérence (consistency ratio) <br>
* CI représente l'indice de cohérence (consistency index) <br>
* RCI représente l'indice de cohérence aléatoire (random consistency index) <br><br>

**CI** <br>
Pour calculer le **CI**, il faut utiliser la fonction suivante <br>
`CI= (λmax-n)/(n-1)` <br>
où <br>
* λmax représente Lambda max total qui est déjà calculé <br>
* n représente le nombre de critère <br>
* `Dans ce cas-ci, le **CI** est égal à 0,04` <br><br>

**RCI** <br>
Le **RCI** est une valeur constante dans la méthode AHP qui dépend du nombre de critères. Ces valeurs sont représentées dans le tableau suivant. <br>
![](https://image.ibb.co/nqWqFS/Tableau_RCI.png) <br>
> Valeur que peut prendre RCI

Dans ce cas-ci, la valeur de **RCI** est de 1,45. <br><br>

**CR** <br>
La valeur du **CR** dans ce cas-ci est 0,03. <br>
Le but de l'exercice ici est d'avoir une valeur de **CR en bas de 10%, soit en bas de 0,10** qui est la valeur seuil normale pour la méthode AHP. Si le résultat avait été plus grand que 0,10, cela aurait signifié qu’un critère pèse trop dans la pondération. Les étapes 1 à 3 doivent donc être recommencé jusqu'à temps que le CR est en bas de 10%. 