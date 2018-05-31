# Choix des critères
![](https://i.imgur.com/agqt2Of.png) <br>
> Apparence de l'interface <br>

La première étape sert à déterminer le nombre de critère qui va être pondéré avec la méthode d'analyse multicritère AHP. Pour chacun de ces critères, il faut sélectionner tous les rasters des différents critères (P_) et écrire son nom **sans accent**. Une fois que tous les critères ont un nom et un raster, il faut appuyer sur la case "Valider les noms des critères". <br>

# Pondération des critères
![](https://i.imgur.com/8w7DIhW.png) <br>
> Apprence de l'interface <br>

Cet onglet permet d'appliquer la logique de comparaison par paire que la méthode d'analyse multicritère AHP permet de faire. Pour plus d'informations sur le fonctionnement de AHP [cliquez ici](https://github.com/ESGALE/Wiki-Guide/wiki/AHP-(Analytic-Hierarchy-Process)). <br>
### Le fonctionnement du plugin
Pour compléter la matrice AHP, l'utilisateur doit uniquement écrire des valeurs dans les cases blanches de la matrice. Les valeurs acceptées sont des chiffres entiers entre 1 et 9 ou des fractions entre 1/2 et 1/9. Si des valeurs négatives doivent être inscrites, par exemple le cas de la pente semi favorable face à la pente favorable dans l'exemple, l'utilisateur doit utiliser une fraction, dans ce cas-ci **1/4**. Les symboles et les lettres ne sont pas acceptés par le plugin. <br>

# Poids des contraintes
![](https://i.imgur.com/ZOY6Zoh.png) <br>
> Apparence de l'interface <br>

Sur cet onglet, l'utilisateur a la possibilité d'ajouter des rasters afin de les unir en un seul raster. Pour cela, l'utilisateur doit déterminer le nombre de contraintes qu'il possède. Dans la première colonne, il doit écrire un poids qui va être attribué au raster correspondant. Habituellement, les valeurs se retrouvent dans un intervalle entre 500 et 1250. <br>
# Matrice de potentialité
![](https://i.imgur.com/SXlwg0w.png) <br>
> Apparence de l'interface <br>

Les critères entrés dans l'onglet "Choix des critères" sont affichés avec leurs valeurs correspondantes. Une couleur de fond est affichée en fonction du résultat. Si les cases sont vertes, cela signifie que le CR (Ratio de cohérence) est inférieur à 10% (0,10), soit la valeur seuil de la méthode AHP. Si les cases sont rouges, cela signifie que la pondération des critères ne suit pas un ordre logique. L'utilisateur doit donc changer la pondération des critères dans l'onglet "Pondération des critères".<br>
Une fois que le CR est inférieur à 10%, l'utilisateur peut ajouter un raster de **zone d'exclusion**. Cette couche sert de masque sur la matrice de potentialité où les pixels vont avoir des valeurs null. De plus, l'utilisateur peut ajouter un raster de **zone de contrainte**. Ce raster est créé dans l'onglet "Poids des contraintes". 
<br>
<br>

***

# Fonctionnement des boutons du plugin pour l'onglet "Pondération"

### Bouton "Valider les noms des critères"
**def "valider" dans le script Python** <br>
La fonction fait deux choses. <br>
1. Elle valide si les noms des critères ont des accents.<br>
   * 1.1 Si oui, un message apparaît à l'utilisateur pour l'avertir de ne pas en mettre. Cela est nécessaire à cause des manipulations dans Python, tout simplement. <br>
   * 1.2 Si non, on ajoute les noms dans une liste qui les gardent en mémoire.
2. Elle initialise la matrice qui est dans l'onglet "Pondération des critères". Donc on récupère le nom des critères pour les mettre dans les en-têtes de la matrice. De plus, elle ajoute des "1" dans sa diagonale et elle mets de la couleurs aux endroits où l'utilisateur n'est pas obligé d'entrer des valeurs.<br>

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

### Bouton "Générer les contraintes"
**def "pbCont" dans le script Python** <br>
La fonction fait 2 choses. <br>
1. Elle pondère les rasters avec la pondération de l'utilisateur. <br>
   * 1.1 Elle attribue le poids en réalisant un Raster Calculator. Elle utilise la fonction retrouvée dans QGIS. <br>
   * 1.2 Elle le fait pour tous les rasters insérés dans la liste. <br>
2. Elle fait un seul raster avec tout les rasters pondérés. <br>
   * 2.1 Elle fait une boucle qui additionne tous les rasters à l'aide d'un Raster Calculator (QGis). <br>
   * 2.2 Le raster final comporte le mot "Fin" dans son nom pour le différencier des autres. <br>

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

# Pondération

## Choix des critères
![](https://i.imgur.com/agqt2Of.png) <br>
> Apparence de l'interface <br>

La première étape sert à déterminer le nombre de critère qui va être pondéré avec la méthode d'analyse multicritère AHP. Pour chacun de ces critères, il faut sélectionner tous les rasters des différents critères (P_) et écrire son nom **sans accent**. Une fois que tous les critères ont un nom et un raster, il faut appuyer sur la case "Valider les noms des critères". <br>

## Pondération des critères
![](https://i.imgur.com/8w7DIhW.png) <br>
> Apprence de l'interface <br>

Cet onglet permet d'appliquer la logique de comparaison par paire que la méthode d'analyse multicritère AHP permet de faire. Pour plus d'informations sur le fonctionnement de AHP [cliquez ici](https://github.com/ESGALE/Wiki-Guide/wiki/AHP-(Analytic-Hierarchy-Process)). <br>
### Le fonctionnement du plugin
Pour compléter la matrice AHP, l'utilisateur doit uniquement écrire des valeurs dans les cases blanches de la matrice. Les valeurs acceptées sont des chiffres entiers entre 1 et 9 ou des fractions entre 1/2 et 1/9. Si des valeurs négatives doivent être inscrites, par exemple le cas de la pente semi favorable face à la pente favorable dans l'exemple, l'utilisateur doit utiliser une fraction, dans ce cas-ci **1/4**. Les symboles et les lettres ne sont pas acceptés par le plugin. <br>

## Poids des contraintes
![](https://i.imgur.com/ZOY6Zoh.png) <br>
> Apparence de l'interface <br>

Sur cet onglet, l'utilisateur a la possibilité d'ajouter des rasters afin de les unir en un seul raster. Pour cela, l'utilisateur doit déterminer le nombre de contraintes qu'il possède. Dans la première colonne, il doit écrire un poids qui va être attribué au raster correspondant. Habituellement, les valeurs se retrouvent dans un intervalle entre 500 et 1250. <br>
## Matrice de potentialité
![](https://i.imgur.com/SXlwg0w.png) <br>
> Apparence de l'interface <br>

Les critères entrés dans l'onglet "Choix des critères" sont affichés avec leurs valeurs correspondantes. Une couleur de fond est affichée en fonction du résultat. Si les cases sont vertes, cela signifie que le CR (Ratio de cohérence) est inférieur à 10% (0,10), soit la valeur seuil de la méthode AHP. Si les cases sont rouges, cela signifie que la pondération des critères ne suit pas un ordre logique. L'utilisateur doit donc changer la pondération des critères dans l'onglet "Pondération des critères".<br>
Une fois que le CR est inférieur à 10%, l'utilisateur peut ajouter un raster de **zone d'exclusion**. Cette couche sert de masque sur la matrice de potentialité où les pixels vont avoir des valeurs null. De plus, l'utilisateur peut ajouter un raster de **zone de contrainte**. Ce raster est créé dans l'onglet "Poids des contraintes". 
<br>
<br>

***

## Fonctionnement des boutons du plugin pour l'onglet "Pondération"

### Bouton "Valider les noms des critères"
**def "valider" dans le script Python** <br>
La fonction fait deux choses. <br>
1. Elle valide si les noms des critères ont des accents.<br>
   * 1.1 Si oui, un message apparaît à l'utilisateur pour l'avertir de ne pas en mettre. Cela est nécessaire à cause des manipulations dans Python, tout simplement. <br>
   * 1.2 Si non, on ajoute les noms dans une liste qui les gardent en mémoire.
2. Elle initialise la matrice qui est dans l'onglet "Pondération des critères". Donc on récupère le nom des critères pour les mettre dans les en-têtes de la matrice. De plus, elle ajoute des "1" dans sa diagonale et elle mets de la couleurs aux endroits où l'utilisateur n'est pas obligé d'entrer des valeurs.<br>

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

### Bouton "Générer les contraintes"
**def "pbCont" dans le script Python** <br>
La fonction fait 2 choses. <br>
1. Elle pondère les rasters avec la pondération de l'utilisateur. <br>
   * 1.1 Elle attribue le poids en réalisant un Raster Calculator. Elle utilise la fonction retrouvée dans QGIS. <br>
   * 1.2 Elle le fait pour tous les rasters insérés dans la liste. <br>
2. Elle fait un seul raster avec tout les rasters pondérés. <br>
   * 2.1 Elle fait une boucle qui additionne tous les rasters à l'aide d'un Raster Calculator (QGis). <br>
   * 2.2 Le raster final comporte le mot "Fin" dans son nom pour le différencier des autres. <br>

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
   * 6.1 S'il y a un raster d'inséré, elle prend soit la matrice de potentialité de l'étape 4.2 (si une zone d'exclusion a été inséré) ou la matrice de potentialité de l'étape 3.1 (si aucune zone d'exclusion a été inséré) et additionne les valeurs de contrainte à cette matrice avec un Raster Calculator. <br>




