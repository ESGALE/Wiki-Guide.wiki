### Cette page contient la description de toutes les fonctions du script python de M. Sentiers. Les fonctions sont classées chronologiquement selon les onglets de M. Sentiers. <br>

# ![](https://i.imgur.com/OHBnmuG.png) Génération couche
## ![](https://i.imgur.com/MvhbK0I.png) Onglet "Cours d'eau"
### Bouton "Générer Strahler"
**def "process" dans le script Python** <br>
La fonction fait X choses. <br>

### Bouton "Générer cours d'eau"
**def "process_CE" dans le script Python** <br>
La fonction fait X choses. <br>

## ![](https://i.imgur.com/MvhbK0I.png) Onglet "Pente"
### Bouton "Générer les pentes"
**def "slopeBut" dans le script Python** <br>
La fonction fait 3 choses. <br>

1. Elle crée des pentes en pourcentage. <br> 
   * 1.1 Elle utilise le MNT qui a été fourni par l'utilisateur dans l'onglet "Paramètres généraux" ainsi que le shapefile de la zone d'étude. <br>
   * 1.2 Elle fait un clip du MNT avec la zone d'étude afin d'augmenter la vitesse de traitement. (Outil ClipGridWithPolygon de Saga) <br>
   * 1.3 Elle fait un filtre de moyenne sur le MNT clippé pour homogénéiser les valeurs voisines. (Outil SimpleFilter de Saga) <br>
   * 1.4 Elle calcule les pentes en pourcentages. (Outil R.Slope.Aspect de Grass) <br>
2. La fonction crée les rasters selon les valeurs saisies par l'utilisateur. <br>
   * 2.1 Elle se crée deux listes. Une servant à récolter le nom des couches et l'autre servant à récolter les valeurs qui serviront pour le Raster Calculator. <br>
   * 2.2 La liste contenant les valeurs est séparée dans une autre liste afin de segmenter les valeurs qui sont séparées par un trait d'union (-). <br>
   * 2.3 Elle fait un Raster Calculator afin de créer le raster selon les indications de l'utilisateur. Pour cela, elle vérifie si le mot "Valeur" est présent dans la deuxième case. Si oui, elle va faire trois Raster Calculator. Le premier servant pour la première case. Le deuxième servant pour la deuxième case. Le troisième servant à additionner les deux premiers calculs afin de n'avoir qu'un Raster pour chaque nom de couche. Si non, elle va seulement faire un Raster Calculator. Exemple de formule qu'elle utilise [raster@1 > valeur1 AND raster@1 < valeur2] (Outil Raster Calculator de QGis) <br>
3. La fonction crée un raster de contrainte de pente si l'utilisateur a entré des valeurs dans une des deux cases conçues à cet effet. <br>
   * 3.1 Elle vérifie si une valeur a été entrée dans la première case. Si oui, elle fait un Raster Calculator avec cette valeur. Elle sait que la première case contient seulement une valeur. Donc sa formule est [raster@1 > valeur]. Si non, il passe à la deuxième case. (Outil Raster Calculator de QGis). <br>
   * 3.2 Elle vérifie si une valeur a été entrée dans la deuxième case. Si oui, elle fait un Raster Calculator avec l'intervalle. Exemple de formule qu'elle utilise [raster@1 > valeur1 AND raster@1 < valeur2]. Si non, elle ne fait rien pour cette case. (Outil Raster Calculator de QGis) <br>
   * 3.3 Elle vérifie si les deux cases ont été remplies par l'utilisateur. Si oui, elle additionne les deux rasters qu'elle a créé (3.1 et 3.2) avec un Raster Calculator. (Outil Raster Calculator de QGis). <br>

## ![](https://i.imgur.com/MvhbK0I.png) Onglet "Autres couches"
### Bouton "Générer les classes de drainage"
**def "drainage" dans le script Python** <br>
La fonction fait une chose. <br>

1. Elle génère trois couches qui regroupent les différentes classes de drainage possibles.
   * 1.1 Elle sélectionne les polygones dans la zone d'étude à l'aide d'un "Intersect" entre la donnée écoforestière et la zone d'étude.
   * 1.2 Elle convertie les valeurs de drainage complexe en valeur "7" à l'aide de la calculatrice de champ.
   * 1.3 Elle crée un nouveau champ à partir des classes de drainage à l'aide de la calculatrice de champ.
   * 1.4 Elle rastérise la couche vectorielle de drainage avec un "Rasterize over".
   * 1.5 Elle extrait chaque catégorie de drainage en fonction de leur classe.

### Bouton "Générer la couche d'écotone"
**def "ecotone" dans le script Python** <br>
La fonction fait X choses. <br>

### Bouton "Générer les points d'intérêts"
**def "pbInteret" dans le script Python** <br>
La fonction fait une chose. <br>

1. Elle crée un raster selon la dimension du champ "val_def" du SHP qui a été inséré dans le comboBox.
   * 1.1 Elle vérifie si le champ "val_def" est dans le SHP. Si non, elle le crée et insère la valeur "1" à tous les entités. Si oui, elle passe à la prochaine étape. Sert pour le rasterize_over (1.4) <br>
   * 1.2 Elle crée une zone tampon variable selon le champ "Dist". (fonction variabledistancebuffer de QGIS). <br>
   * 1.3 Elle crée un raster avec l'extent du MNT d'origine et met toutes les valeurs à 0. (fonction Raster Calculator de SAGA). <br>
   * 1.4 Elle ajoute les valeurs des zones tampons par dessus le nouveau raster créé. (fonction rasterize_over de GdalOgr) <br>

## ![](https://i.imgur.com/MvhbK0I.png) Onglet "Zone d'exclusion"
### Bouton "Générer les zones d'exclusion"
**def "pbExclu" dans le script Python** <br>
La fonction fait X choses. <br>

1. Elle crée un raster avec les zones d'exclusion pour l'hydrographie. (Si coché) <br>
   * 1.1

2. Elle crée un raster avec les zones d'exclusion pour les pentes. (Si coché)
   * 2.1 Elle fait un clip entre le MNT et la zone d'étude. (fonction clipgridwithpolygon de Saga) <br>
   * 2.2 Elle fait un filtre de moyenne sur la couche MNT clippé. (fonction simplefilter de Saga) <br>
   * 2.3 Elle calcul les pentes en pourcentage avec l'outil. (fonction r.slope.aspect de Grass) <br>
   * 2.4 Elle vérifie si l'utilisateur a entré une valeur dans la première case. Si oui, elle fait un Raster Calculator avec la valeur. [raster@1 > valeur]. Si non, elle passe à l'autre étape. (fonction Raster Calculator de QGIS) <br>
   * 2.5 Elle vérifie si l’utilisateur a entré des valeurs dans la deuxième case. Si oui, elle fait un Raster Calculator avec les valeurs . [raster@1 > valeur AND raster@1 < valeur]. Si non, elle passe à l'autre étape. (fonction Raster Calculator de QGIS) <br>
   * 2.6 Si les deux cases ont été cochées, elle additionne les deux raster afin d'en avoir qu'un. (fonction Raster Calculator de QGIS) <br>

# ![](https://i.imgur.com/OHBnmuG.png) Pondération
## ![](https://i.imgur.com/MvhbK0I.png) Onglet "Choix critères"
### Bouton "Valider les noms des critères"
**def "valider" dans le script Python** <br>
La fonction fait deux choses. <br>
1. Elle valide si les noms des critères ont des accents.<br>
   * 1.1 Si oui, un message apparaît à l'utilisateur pour l'avertir de ne pas en mettre. Cela est nécessaire à cause des manipulations dans Python, tout simplement. <br>
   * 1.2 Si non, on ajoute les noms dans une liste qui les gardent en mémoire.
2. Elle initialise la matrice qui est dans l'onglet "Pondération des critères". Donc on récupère le nom des critères pour les mettre dans les en-têtes de la matrice. De plus, elle ajoute des "1" dans sa diagonale et elle mets de la couleurs aux endroits où l'utilisateur n'est pas obligé d'entrer des valeurs.<br>

## ![](https://i.imgur.com/MvhbK0I.png) Onglet "Pondération critères"
### Bouton "Calculer les poids"
**def "valider3" dans le script Python** <br>
La fonction fait 5 choses. <br>
1. Elle valide les valeurs que l'utilisateur a entré dans la matrice. <br>
   * 1.1 Les valeurs possibles sont les suivantes: ["1/2", "1/3", "1/4", "1/5", "1/6", "1/7", "1/8", "1/9", "1", "2", "3", "4", "5", "6", "7", "8", "9"]. <br>
   * 1.2 Si une valeur autre que les valeurs possibles est écrite, alors elle va afficher la cellule correspondante avec un fond rouge. Cela facilite l'utilisateur pour trouver l'erreur. <br>
2. Elle complète l'inverse de la diagonale (case vertes) dans la matrice. <br>
   * 2.1 Elle le fait seulement si la valeur est possible. <br>
   * 2.2 Pour y arriver, elle se crée une matrice deux par deux en interne. Elle copie donc les valeurs saisies par l'utilisateur et les copie dans cette matrice interne. Elle prend aussi la valeur saisie par l'utilisateur et calcule sa fraction pour compléter l'inverse de la diagonale. La librairie Numpy est utilisée pour cette étape. <br>
3. Elle calcule le poids de chaque critère en fonction des entrées de l'utilisateur. <br>
   * 3.1 Une fois sa matrice interne complétée, elle fait la somme des colonnes (avec Numpy). <br>
   * 3.2 Elle crée une nouvelle matrice deux par deux. Cette matrice est normalisée. Elle calcule donc la valeur de la case par le total de sa colonne. <br>
   * 3.3 Sur la matrice normalisée, elle calcule la somme des rangs (avec Numpy). <br>
   * 3.4 Elle se crée une variable qui divise "1" par le nombre de critères (permet d'avoir la variable "nombre de critère"). <br>
   * 3.5 Maintenant, elle est prête pour calculer la pondération de chaque critère. Elle se crée une matrice et y calcule [la somme des rangs (3.3) * le nombre de critère (3.4)] <br>
   * 3.6 Ces poids sont alors affichés dans la matrice de l'onglet "Matrice de potentialité". <br>
4. Elle calcule le ratio de cohérence lambda <br>
   * 4.1 Pour ce faire, elle se crée une liste et multiplie le poids du critère (3.5) par sa somme de colonne (3.1). <br>
   * 4.2 Elle additionne par la suite tous les éléments de cette liste. Cela donne le lambda max. <br>
   * 4.3 Elle calcule le CI (coherence index) en réalisant la division suivante[(lamda max - nombre de critère) / (nombre de critère - 1)]  <br>
   * 4.4 Pour le RCI, elle possède une liste avec toutes les valeurs possibles entre 0 et 10 [0,0,0.58,0.9,1.12,1.24,1.32,1.41,1.45,1.49]. Elle vérifie donc quelle valeur prendre selon le nombre de critères que l'utilisateur utilise. <br>
   * 4.5 Elle fait le calcul suivant: [CR = CI / RCI] <br>
   * 4.6 La valeur du CR est ensuite affichée dans l'onglet "Matrice de potentialité". <br>
5. Elle vérifie si la matrice est cohérente selon la valeur du CR calculée à l'étape 4. <br>
   * 5.1 Si la matrice est cohérence, elle va afficher les valeurs dans l'onglet "Matrice de potentialité" en vert. Sinon, elles vont être en rouge. <br>

## ![](https://i.imgur.com/MvhbK0I.png) Onglet "Poids contraintes"
### Bouton "Générer les contraintes"
**def "pbCont" dans le script Python** <br>
La fonction fait 2 choses. <br>
1. Elle pondère les rasters avec la pondération de l'utilisateur. <br>
   * 1.1 Elle attribue le poids en réalisant un Raster Calculator. Elle utilise la fonction retrouvée dans QGIS. <br>
   * 1.2 Elle le fait pour tous les rasters insérés dans la liste. <br>
2. Elle fait un seul raster avec tout les rasters pondérés. <br>
   * 2.1 Elle fait une boucle qui additionne tous les rasters à l'aide d'un Raster Calculator (QGis). <br>
   * 2.2 Le raster final comporte le mot "Fin" dans son nom pour le différencier des autres. <br>

## ![](https://i.imgur.com/MvhbK0I.png) Onglet "Matrice de potentialité"
### Bouton "Attribuer les poids aux critères"
**def "AttPoids" dans le script Python** <br>
La fonction fait 6 choses. <br>
1. Elle vérifie si le cr est inférieur à 0,1 avant de commencer. <br>
2. Elle crée un raster pour chaque couche qui a été pondéré avec AHP. <br>
   * 2.1 Elle prend donc la valeur qui est inscrite à côté du nom de la couche (avec une liste). <br>
   * 2.2 Elle prend le raster qui a été inséré dans l'onglet "Choix critères" (avec une liste). <br>
   * 2.3 Elle fait un Raster Calculator et attribue la valeur AHP sur le raster correspondant. <br>
3. Une fois que l'ensemble des raster ont été pondérés, ils sont réunis en un seul raster (avec un Raster Calculator). <br>
4. La fonction calcule l'inverse de la matrice. <br>
   * 4.1 Elle fait un Raster Calculator avec l'équation suivante [(1 - raster@1) * 100].<br>
5. Elle vérifie si l'utilisateur a inséré un raster pour les zones d'exclusions. <br>
   * 5.1 S'il y a un raster d'inséré, elle met des valeurs **Null** à l'endroit où il y a des valeurs. (Outil translate de gdalogr. Il transforme les "1" en "Null") <br>
   * 5.2 Elle additionne la matrice de potentialité (3.1) avec le raster des zones d'exclusions (4.1) à l'aide d'un Raster Calculator. <br>
6. Elle vérifie si l'utilisateur a inséré un raster pour les zones de contraintes. <br>
   * 6.1 S'il y a un raster d'inséré, elle prend soit la matrice de potentialité de l'étape 4.2 (si une zone d'exclusion a été inséré) ou la matrice de potentialité de l'étape 3.1 (si aucune zone d'exclusion a été inséré) et additionne les valeurs de contrainte à cette matrice avec un Raster Calculator. <br><br>

# ![](https://i.imgur.com/OHBnmuG.png) Génération corridors
## ![](https://i.imgur.com/MvhbK0I.png) Onglet "Création des corridors"
### Bouton "Générer les corridors"
**def "chemin" dans le script Python** <br>
La fonction fait 5 choses. <br>
1. Elle récupère la couche choisie comme étant la matrice de potentialité.
2. Elle crée un raster vide avec les mêmes dimensions que la matrice de potentialité à l'aide d'un Raster Calculator.
3. Elle commence le processus itératif qui va être répété jusqu'à avoir le nombre de corridors désirés. 
   * 3.1 Elle calcule la matrice de coûts cumulatifs à l'aide de l'algorithme "r.cost.points" de GrassGIS.
   * 3.2 Elle calcule le chemin de moindre coût à partir de la matrice de coûts cumulatifs avec l'algorithme "Least cost path" de Saga GIS.
   * 3.3 Elle crée une zone tampon sur le chemin généré avec la largeur qui a été défini sur le plugin.
   * 3.4 Elle importe la couche du corridor dans l'interface QGIS.
   * 3.5 Elle rasterise la couche du corridor avec l'algorithme "Rasterize" de GDAL/OGR.
   * 3.6 Elle attribue une valeur de 0,1 aux pixels du raster du corridor avec un Raster Calculator de SAGA GIS.
   * 3.7 Elle additionne le dernier raster créé par 1 (raster + 1) et multiplie ce résultat avec la matrice de potentialité à l'aide du Raster Calculator de QGIS.
4. Elle regroupe les corridors créés durant le processus itératif en une seule couche à l'aide de l'algorithme "Merge vector layers" de QGIS.
5. Elle importe la couche contenant tous les corridors générés.

## ![](https://i.imgur.com/MvhbK0I.png) Onglet "Hiérarchisation des corridors"
### Bouton "Hiérarchiser les corridors"
**def "make_stat" dans le script Python** <br>
La fonction fait 4 choses.
1. Elle récupère la couche contenant les corridors.
2. Elle additionne toutes les couches sélectionnées comme un critère d'intérêt du marcheur en une seule matrice à l'aide du Raster Calculator de QGIS.
3. Elle fait la somme des pixels de la matrice dernièrement générée se retrouvant sous chacun des corridors avec l'algorithme "Zonal statistics" de QGIS. La somme des valeurs vont être dans le nouveau champ intitulé "Score_sum".
4. Elle met à jour les entités dans la couche des corridors pour éviter d'avoir à réimporter la couche des corridors. 

 