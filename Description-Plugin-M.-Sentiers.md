![](https://i.imgur.com/9mAnDqq.png)
L'entièreté du plugin (M. Sentiers) offert sur notre page [GitHub](https://github.com/ESGALE/Wiki-Guide/releases) est décrit dans cette section. Pour que M. Sentiers fonctionne, la version 2.18.12 de QGIS doit être installé. Cette version est téléchargeable à cette [adresse](https://www.qgis.org/fr/site/forusers/download.html#). <br><br>
Le but de M. Sentiers est d'automatiser certaine manipulation afin de faciliter la tâche de l'utilisateur pour arriver au résultat final, soit l'obtention de corridors potentiels pour élaborer des sentiers pédestres. ESGALE sait que les gens qui utiliseront M. Sentiers ne seront pas toujours des experts en géomatique. C'est pour cette raison qu'une section complète a été créé sur le Wiki afin d'expliquer le fonctionnement de M. Sentiers. <br><br>
Voici la [vidéo](https://www.youtube.com/watch?v=wZZ7oFKsKzY) qui explique le fonctionnement de M. Sentiers. <br><br>

# Paramètres généraux
![](https://i.imgur.com/x7mS6zT.png)<br>
## MNT<br>
## Couche écoforestière<br>
## Zone d'étude<br>
## Dossier de travail<br><br>

# Génération des couches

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

***

## Fonctionnement des boutons du plugin pour l'onglet "Génération des couches"

### Bouton "Générer les contraintes de pente"
**def "slopeBut" dans le script Python** <br>
La fonction fait 3 choses. <br>

1. Le plugin crée des pentes en pourcentage. <br> 
   1.1 Il utilise le MNT qui a été fourni par l'utilisateur dans l'onglet "Paramètres généraux" ainsi que le shp de la zone d'étude. <br>
   1.2 Il fait un clip de du MNT avec la zone d'étude afin d'augmenter la vitesse de traitement. (Outil ClipGridWithPolygon de Saga) <br>
   1.3 Il fait un filtre de moyenne sur le MNT clippé pour homogénéisé les valeurs voisines. (Outil SimpleFilter de Saga) <br>
   1.4 Il calcul les pentes en pourcentages. (Outil R.Slope.Aspect de Grass) <br>
2. Le plugin crée les rasters selon les valeurs saisies par l'utilisateur. <br>
   2.1 Il se crée deux listes. Une servant à récolter le nom des couches et l'autre servant à récolter les valeurs qui serviront pour le Raster Calculator. <br>
   2.2 La liste contenant les valeurs est séparé dans une autre liste afin de segmenter les valeurs qui sont séparés par un trait d'union (-). <br>
   2.3 Il fait un Raster Calculator afin de créer le raster selon les indications de l'utilisateur. Pour ce faire, il vérifie si le mot "Valeur" est présent dans la deuxième case. Si oui, il va faire trois Raster Calculator. Le premier servant pour la première case. Le deuxième servant pour la deuxième case. Le troisième servant à additionner les deux premiers afin de n'avoir qu'un Raster pour chaque nom de couche. Si non, il va seulement faire un Raster Calculator. Exemple de formule qu'il utilise [raster@1 > valeur1 AND raster@1 < valeur2] (Outil Raster Calculator de QGis) <br>
3. Le plugin crée un raster de contrainte de pente si l'utilisateur a entré des valeurs dans une des deux cases conçu à cet effet. <br>
   * 3.1 Il vérifie si une valeur a été entrée dans la première case. Si oui, il fait un Raster Calculator avec cette valeur. Il sait que la première case contient seulement une valeur. Donc sa formule est [raster@1 > valeur]. Si non, il passe à la deuxième case. (Outil Raster Calculator de QGis). <br>
   3.2 * Il vérifie si une valeur a été entrée dans la deuxième case. Si oui, il fait un Raster Calculator avec l'intervalle. Exemple de formule qu'il utilise [raster@1 > valeur1 AND raster@1 < valeur2]. Si non, il ne fait rien pour cette case. (Outil Raster Calculator de QGis) <br>
   3.3 * Il vérifie si les deux cases ont été rempli par l'utilisateur. Si oui, il additionne les deux rasters qu'il a créé (3.1 et 3.2) avec un Raster Calculator. (Outil Raster Calculator de QGis).
