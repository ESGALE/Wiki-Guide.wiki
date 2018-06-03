# ![](https://i.imgur.com/cI4QNhg.png)
L'entièreté du plugin (M. Sentiers) offert sur notre page [GitHub](https://github.com/ESGALE/Wiki-Guide/releases) est décrit dans cette section. Pour que M. Sentiers fonctionne, la version 2.18.12 de QGIS doit être installé. Cette version est téléchargeable à cette [adresse](https://www.qgis.org/fr/site/forusers/download.html#). <br><br>
Le but de M. Sentiers est d'automatiser certaine manipulation afin de faciliter la tâche de l'utilisateur pour arriver au résultat final, soit l'obtention de corridors potentiels pour élaborer des sentiers pédestres. ESGALE sait que les gens qui utiliseront M. Sentiers ne seront pas toujours des experts en géomatique. C'est pour cette raison qu'une section complète a été créé sur le Wiki afin d'expliquer le fonctionnement de M. Sentiers. <br><br>
Voici la [vidéo](https://www.youtube.com/watch?v=wZZ7oFKsKzY) qui explique le fonctionnement de M. Sentiers. <br><br>

# ![](https://i.imgur.com/kEwZA9r.png) Paramètres généraux
![](https://i.imgur.com/x7mS6zT.png)<br>
## MNT<br>
## Couche écoforestière<br>
## Zone d'étude<br>
## Dossier de travail<br><br>

# ![](https://i.imgur.com/kEwZA9r.png) Génération des couches

## Cours d'eau<br>
Une étape importante est la création de cours d'eau généré à partir du MNT. Cet onglet va permettre à l'utilisateur d'avoir ses cours d'eau permanents et intermittents avec une zone tampon prédéfini.<br>
![](https://i.imgur.com/Oc14Z9n.png)<br> 
### Choisir le nombre de classe de pente <br> 
Premièrement, le plugin va générer une matrice de Strahler avec l'outils "strahlerorder" de Saga GIS<br>

## Pente<br>
L'onglet pente permet à l'utilisateur de générer des matrices de pentes en pourcentage à partir du MNT fourni dans l'onglet paramètre généraux. <br>
![](https://i.imgur.com/hD33uei.png)
### Choisir le nombre de classe de pente <br> 
Pour débuter, l'utilisateur doit choisir le nombre de classe de pente qu'il désire. Pour ce faire, un espace (en rouge sur l'image) est disponible pour changer le nombre de classe. Une fois que le nombre de classe est déterminé, il faut remplir le tableau d'une façon précise. <br>
### Remplir le tableau <br>
Afin que le plugin fonctionne correctement, il faut saisir les entrées dans le tableau d'une façon précise. En premier lieu, il faut écrire les noms que vont porter les matrices de pentes (en bleu sur l'image) dans la colonne "Nom". <br> La colonne "1ère intervalle" sert à déterminer les pourcentages de pentes que va constituer cette matrice. Voici les règles à suivre pour écrire l'intervalle.<br>
* Cette intervalle est constitué de deux nombres. 
* Le premier nombre doit être plus petit que le deuxième nombre
* Le premier nombre doit être suivi d'un trait d'union et du deuxième nombre.
* **Exemple d'écriture à suivre: 10-20**
* Exemples à ne pas suivre: 10 - 20 | 20-10 | 10 20 <br>

La colonne "2ème intervalle" doit respecter les mêmes règles que la colonne "1ère intervalle". Elle sert dans le cas où l'utilisateur veut être plus précis dans les limites des pentes pour représenter un type de pente (en vert sur l'image). Lorsque cette colonne n'est pas utilisé, le mot "Valeur" doit être inscrit dans les cases. De plus, il ne doit pas avoir de valeur dans cette colonne si la colonne "1ère intervalle" n'est pas utilisée. <br>
### Générer les contraintes liés aux pentes
Un bouton à cocher est disponible afin de permettre à l'utilisateur de pouvoir générer un matrice de contrainte lié aux pentes. Deux espaces blanches sont disponibles à l'utilisateur pour préciser cette matrice de contrainte. Toute fois, il faut suivre la façon précise pour que le plugin fonctionne. <br> 
* La première case blanche sert à déterminer la valeur maximale toléré. Donc, si l'utilisateur écrit 60, les pentes en haut de 60% vont être des contraintes.<br>
* La deuxième case blanche sert à préciser cette matrice. Par exemple, l'utilisateur détermine que des pentes entre 0% et 5% sont contraignantes. Il peut donc écrire dans la deuxième case: 0-5 . Il doit suivre les même règles d'écritures expliqué au point "Remplir le tableau".  


## Autres couches<br>

## Zone d'exclusion

# ![](https://i.imgur.com/kEwZA9r.png) Pondération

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

# ![](https://i.imgur.com/kEwZA9r.png) Génération des corridors <br>
## Création des corridors

Nous entrons maintenant dans la dernière grosse partie du plugin. Il s'agît de générer les corridors et de les hiérarchiser. Pour les générer, il faut les données suivantes: 
* La matrice de potentialité générée à l'étape précédente
* Un point de départ en format vectoriel
* Un point d'arrivée en format vectoriel
   
![](https://i.imgur.com/cIblgcs.png)

Il faut choisir le point de départ au **Point A** et le point d'arrivée au **Point B**. Ensuite, il faut choisir le nombre de corridors que l'on souhaite créer. Finalement, il reste à choisir la largeur désirée pour les corridors en mètres. **Attention**, il s'agît ici d'une largeur de corridor, et non d'un rayon.

Il ne reste plus qu'à appuyer sur le bouton "Générer les corridors".

## Hiérarchisation des corridors
La dernière étape consiste à hiérarchiser les corridors créés. La méthode de hiérarchisation retenue est d'utiliser les critères faisant partie de l'intérêt du marcheur. La première étape est de choisir la couche vectorielle contenant les corridors. Ensuite, il faut choisir le nombre de critères utilisés pour caractériser l'intérêt du marcheur et indiquer quelles couches contiennent les informations sur ces couches.

![](https://i.imgur.com/uwBzzt3.png)

Dans l'exemple, il y avait trois critères reliés à l'intérêt du marcheur:
* Les écotones
* Les points d'intérêts
* La proximité de cours d'eau permantent

Il ne reste plus qu'à appuyer sur le bouton "Hiérarchiser les corridors". Dans la couche générée, il va y avoir un nouveau champ intitulé "Score". Plus la valeur de ce champ est élevée, plus le corridor sera considéré comme étant "meilleur".


***
## Fonctionnement des boutons du plugin pour l'onglet "Génération corridors"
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
2. Pour chaque couche choisie comme un critère d'intérêt du marcheur, la fonction calcule la somme des pixels sous chacun des corridors avec un "Zonal statistics" de QGIS. Les valeurs possibles sur les couches sont soit 0 ou 1.
3. Elle importe la couche avec les nouveaux champs.
4. Elle additionne l'ensemble des champs et mets le total dans un nouveau champ intitulé "Score". 