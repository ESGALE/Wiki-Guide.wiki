# Création des corridors
Nous entrons maintenant dans la dernière grosse partie du plugin. Il s'agît de générer les corridors et de les hiérarchiser. Pour les générer, il faut les données suivantes: 
* La matrice de potentialité générée à l'étape précédente
* Un point de départ en format vectoriel
* Un point d'arrivée en format vectoriel
   
![](https://i.imgur.com/cIblgcs.png)

Il faut choisir le point de départ au **Point A** et le point d'arrivée au **Point B**. Ensuite, il faut choisir le nombre de corridors que l'on souhaite créer. Finalement, il reste à choisir la largeur désirée pour les corridors en mètres. **Attention**, il s'agît ici d'une largeur de corridor, et non d'un rayon.

Il ne reste plus qu'à appuyer sur le bouton [**Générer les corridors**](https://github.com/ESGALE/Wiki-Guide/wiki/Description-Code-Python-MSentiers#bouton-g%C3%A9n%C3%A9rer-les-corridors) qui va créer la couche vectorielle suivante:
* corridorMerge.shp

# Hiérarchisation des corridors
La dernière étape consiste à hiérarchiser les corridors créés. La méthode de hiérarchisation retenue est d'utiliser les critères faisant partie de l'intérêt du marcheur. La première étape est de choisir la couche vectorielle contenant les corridors. Ensuite, il faut choisir le nombre de critères utilisés pour caractériser l'intérêt du marcheur et indiquer quelles couches contiennent les informations sur ces couches.

![](https://i.imgur.com/Odoby3v.png)

Dans l'exemple, il y avait trois critères reliés à l'intérêt du marcheur:
* Les écotones
* Les points d'intérêts
* La proximité de cours d'eau permantent

Il ne reste plus qu'à appuyer sur le bouton [**Hiérarchiser les corridors**](https://github.com/ESGALE/Wiki-Guide/wiki/Description-Code-Python-MSentiers#-onglet-hi%C3%A9rarchisation-des-corridors). Il n'y a pas de nouvelle couche générée à cette étape. Il s'agit simplement d'une mise à jour de la couche "corridorMerge.shp". Par contre, il va y avoir un nouveau champ intitulé "Score_sum". Plus la valeur de ce champ est élevée, plus le corridor sera considéré comme étant "meilleur".


***
# Fonctionnement des boutons du plugin pour l'onglet "Génération corridors"
### Bouton "Générer les corridors"
**def "chemin" dans le script Python**<br>
La fonction fait 5 choses.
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


### Bouton "Hiérarchiser les corridors"
**def "make_stat" dans le script Python**<br>
La fonction fait 4 choses.
1. Elle récupère la couche contenant les corridors.
2. Elle additionne toutes les couches sélectionnées comme un critère d'intérêt du marcheur en une seule matrice à l'aide du Raster Calculator de QGIS.
3. Elle fait la somme des pixels de la matrice dernièrement générée se retrouvant sous chacun des corridors avec l'algorithme "Zonal statistics" de QGIS. La somme des valeurs vont être dans le nouveau champ intitulé "Score_sum".
4. Elle met à jour les entités dans la couche des corridors pour éviter d'avoir à réimporter la couche des corridors. 