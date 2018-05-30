# Choix des critères
La première étape est de déterminer le nombre de critère qui va être pondérer avec la méthode d'analyse multicritère AHP. Pour chacun de ces critères, il faut écrire son nom **sans accent** et sélectionner sa couche raster. Une fois que tous les critères ont un nom et un raster, il faut appuyer sur la case "Valider les noms des critères". <br>
# Pondération des critères
Cet onglet permet d'appliquer la logique de comparaison par pair que la méthode d'analyse multicritère AHP permet de faire. Pour plus d'information sur le fonctionnement de AHP [cliquez ici](https://github.com/ESGALE/Wiki-Guide/wiki/AHP-(Analytic-Hierarchy-Process)). <br>
### Le fonctionnement du plugin
Pour compléter la matrice AHP, l'utilisateur doit uniquement écrire des valeurs dans les cases blanches de la matrice. Les valeurs acceptées sont des chiffres entiers entre 1 et 9 ou des fraction entre 1/2 et 1/9. Si des valeurs négatives doivent être inscrites, par exemple le cas de la pente semi favorable face à la pente favorable dans l'exemple, l'utilisateur doit utiliser une fraction, dans ce cas-ci **1/4**. Les symboles et les lettres ne sont pas acceptés par le plugin. <br>
# Poids des contraintes
Sur cet onglet, l'utilisateur à la possibilité d'ajouter des rasters afin de les unir en un seul raster. Pour ce faire, l'utilisateur doit déterminer le nombre de contraintes qu'il possède. Dans la première colonne, il doit écrire un poids qui va être attribué au raster correspondant. Habituellement, les valeurs sont dans l'intervalle 500-1250. <br>
# Matrice de potentialité
Les critères entrés dans l'onglet "Choix des critères" sont affichés avec leur valeurs correspondantes. Une couleur de fond est affichée. Si les cases sont vertes, cela signifie que le CR (Ratio de cohérence) est inférieur à 10% (0,10), soit la valeur seuil de la méthode AHP. Si les cases sont rouges, cela signifie que la pondération des critères ne suit pas une ordre logique. Il faut donc que l'utilisateur change la pondération des critères dans l'onglet "Pondération des critères".<br>
Une fois que le CR est inférieur à 10%, l'utilisateur peut ajouter un raster de **zone d'exclusion**. Cela fait en sorte que la matrice de potentialité aura des valeurs null à l'endroit du raster de la zone d'exclusion. De plus, l'utilisateur peut ajouter un raster de **zone de contrainte**. Ce raster est créé dans l'onglet "Poids des contraintes". 
<br>
<br>

***

## Fonctionnement des boutons du plugin pour l'onglet "Pondération"
### Bouton "Valider les noms des critères"
**def Valider dans le script Python** <br>
La fonction fait deux choses. <br>
1. Il valide si les noms des critères ont des accents.<br>
   1.1 Si oui, un message apparaît à l'utilisateur pour l'avertir de ne pas en mettre. Cela est nécessaire à cause des manipulations dans Python, tout simplement. <br>
   1.2 Si non, on ajoute les noms dans une liste qui garde les noms en mémoire.
2. Il initialise la matrice qui est dans l'onglet "Pondération des critères". Donc on récupère le nom des critères pour les mettre dans les en-têtes de la matrice. De plus, il ajoute des "1" dans sa diagonale et il mets de la couleurs aux endroits où l'utilisateur n'est pas obligé d'entrer des valeurs.
