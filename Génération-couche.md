# Cours d'eau<br>
Une étape importante est la création de cours d'eau généré à partir du MNT. Cet onglet va permettre à l'utilisateur d'avoir ses cours d'eau permanents et intermittents avec une zone tampon prédéfini.<br>
![](https://i.imgur.com/Oc14Z9n.png)<br> 
Premièrement, le plugin va générer une matrice de Strahler avec l'outils "strahlerorder" de Saga GIS

La première étape consiste à lisser les trous et les pics du MNT. Cela permet d'éviter la formation de cuvettes qui peuvent affecter les calculs d’écoulement de l’eau. La fonction « Fill sinks » (figure 4) du plugin SAGA GIS, qui est implémentée dans QGIS, permet de corriger ce problème. 
                    
À partir de ce nouveau MNT, dont les cuvettes et les pics ont été retirés, l’extraction des cours d’eau peut se faire. Le prochain outil à employer est « Strahler Order » de SAGA GIS. Cet outil sert à classifier le réseau hydrographique.
La hiérarchisation de Strahler va attribuer un ordre d’importance à chaque branche du réseau, 1 étant le plus faible, car il n’a pas d’affluent. Lorsque deux branches du même ordre se rejoignent, la valeur de l’ordre est augmentée de 1. Si deux branches d’ordres différents se rejoignent, l’ordre le plus important est conservé (figure 5).
Il faut ensuite classer les ordres obtenus de façon à pouvoir les employer comme facteur de décision. C’est pourquoi il est nécessaire d’extraire les ordres correspondants aux cours d’eau permanents et intermittents. La classification peut être effectuée en comparant la valeur des ordres obtenus avec des données de référence telles que les cours d’eau de la Base de données topographique du Québec (BDTQ). Dans notre cas, les cours d’eau permanents ont un ordre de 10 et 11, et les cours d’eau intermittents de 8 et 9. Les ordres sélectionnés doivent être convertis en polyligne.
 
On veut limiter le nombre de sentiers qui traversent les cours d’eau et leurs zones inondables. Ainsi, un buffer de 10 m s’applique sur les cours d’eau permanents et de 5 m pour les cours d’eau intermittents. Aussi, on doit rajouter un buffer de 5 m supplémentaire au buffer de 10 m sur la couche des cours d’eau permanents. Cette dernière zone sera considérée comme favorable pour la potentialité.


# Pente<br>
L'onglet pente permet à l'utilisateur de générer des matrices de pentes en pourcentage à partir du MNT fourni dans l'onglet paramètre généraux. <br>
![](https://i.imgur.com/hD33uei.png) <br>
**Choisir le nombre de classe de pente** <br> 
Pour débuter, l'utilisateur doit choisir le nombre de classe de pente qu'il désire. Pour ce faire, un espace (en rouge sur l'image) est disponible pour changer le nombre de classe. Une fois que le nombre de classe est déterminé, il faut remplir le tableau d'une façon précise. <br><br>

**Remplir le tableau** <br>
Afin que le plugin fonctionne correctement, il faut saisir les entrées dans le tableau d'une façon précise. En premier lieu, il faut écrire les noms que vont porter les matrices de pentes (en bleu sur l'image) dans la colonne "Nom". <br> La colonne "1ère intervalle" sert à déterminer les pourcentages de pentes que va constituer cette matrice. Voici les règles à suivre pour écrire l'intervalle.<br>
* Cette intervalle est constitué de deux nombres. 
* Le premier nombre doit être plus petit que le deuxième nombre
* Le premier nombre doit être suivi d'un trait d'union et du deuxième nombre.
* **Exemple d'écriture à suivre: 10-20**
* Exemples à ne pas suivre: 10 - 20 | 20-10 | 10 20 <br>

La colonne "2ème intervalle" doit respecter les mêmes règles que la colonne "1ère intervalle". Elle sert dans le cas où l'utilisateur veut être plus précis dans les limites des pentes pour représenter un type de pente (en vert sur l'image). Lorsque cette colonne n'est pas utilisé, le mot "Valeur" doit être inscrit dans les cases. De plus, il ne doit pas avoir de valeur dans cette colonne si la colonne "1ère intervalle" n'est pas utilisée. <br><br>

**Générer les contraintes liés aux pentes**<br>
Un bouton à cocher est disponible afin de permettre à l'utilisateur de pouvoir générer un matrice de contrainte lié aux pentes. Deux espaces blanches sont disponibles à l'utilisateur pour préciser cette matrice de contrainte. Toute fois, il faut suivre la façon précise pour que le plugin fonctionne. <br> 
* La première case blanche sert à déterminer la valeur maximale toléré. Donc, si l'utilisateur écrit 60, les pentes en haut de 60% vont être des contraintes.<br>
* La deuxième case blanche sert à préciser cette matrice. Par exemple, l'utilisateur détermine que des pentes entre 0% et 5% sont contraignantes. Il peut donc écrire dans la deuxième case: 0-5 . Il doit suivre les même règles d'écritures expliqué au point "Remplir le tableau".  <br>

**Bouton [Générer les pentes](https://github.com/ESGALE/Wiki-Guide/wiki/Description-Code-Python-MSentiers#bouton-g%C3%A9n%C3%A9rer-les-pentes)**<br>
Une fois le bouton Générer les pentes est appuyés, le résultat donne des rasters. Le nombre de raster varie selon le nombre de classe que l'utilisateur à choisit. Voici des exemples de nom de raster pour l'image présentée: <br>
* [P_PenteFavorable](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#p_pentefavorable-) <br>
* [P_PenteSemiFavorable](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#p_pentesemifavorable-) <br>
* [P_PenteNonFavorable](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#p_pentenonfavorable-) <br>
De plus, si l'utilisateur à coché "générer les contraintes de pente", un raster supplémentaire est créé. Voici le nom du raster : <br>
* [C_slopeContrainte](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#c_slopecontrainte-) <br>


# Autres couches<br>
![](https://i.imgur.com/c0aCwPf.png) <br><br>

## Drainage
Afin de générer une couche de drainage, M. Sentiers utilise la donnée écoforestière, le MNT ainsi que la zone d'étude, tous insérées dans l'onglet "Paramètre généraux". En bref, il vérifie dans la donné écoforestière le champ "CL_DRAI" et les classes en trois catégories. <br>
* La catégorie "Bon" équivaut aux champs "0,1,2". <br>
* La catégorie "Mésique" équivaut aux champs "3,4". <br>
* La catégorie "Mauvais" équivaut aux champs "5,6". <br>

En se basant sur le guide de la [carte écoforestière](https://www.mffp.gouv.qc.ca/forets/inventaire/pdf/norme-stratification.pdf), vous remarquerez que la classe "CL_DRAI" contient deux chiffres. M. Sentiers tient compte du premier seulement, car le deuxième n'est qu'une spécification supplémentaire. <br><br>
Le bouton "[Générer les classes de drainages](https://github.com/ESGALE/Wiki-Guide/wiki/Description-Code-Python-MSentiers#bouton-g%C3%A9n%C3%A9rer-les-classes-de-drainage)" créé trois rasters, soit une pour chaque classe de drainage. <br>
* P_ClasseDrainageBon <br>
* P_ClasseDrainageMesique <br>
* P_ClasseDrainageMauvais <br>

## Écotone
Afin de générer une couche d'écotone, M. Sentiers utilise la donnée écoforestière, le MNT ainsi que la zone d'étude, tous insérées dans l'onglet "Paramètre généraux". En bref, il vérifie dans la donnée écoforestière le champ "GR_ESS". Ce champ peut être composé de plusieurs codes différents. Un code est composé de 2 lettres. Afin de générer des écotones, soit des changements de types de peuplements, M. Sentiers ne garde que le premier code du champ. La largeur de ces écotones peuvent être spécifiée par l'utilisateur. <br>
Le bouton "Générer la couche d'écotones" crée un raster : <br>
* P_Ecotone <br> 

## Points d'intérêts
Afin de générer une couche de points d'intérêts, M. Sentiers utilise la donnée du comboBox "Fichier vectoriel contenant les points d'intérêts" ainsi que le MNT de l'onglet "Paramètre généraux". En bref, il utilise le SHP fourni par l'utilisateur et crée une zone tampon pour chaque points d'intérêts. Cette zone tampon est variable pour chaque points d'intérêt et se basse sur l'attribut **"Dist"**. Il est donc primordiale que la champ **"Dist"** soit défini dans la table attributaire du SHP. Cette valeur est en mètre. Donc, si un point d'intérêt est considéré comme important, il devrai avoir une valeur plus élevé que les autres. Le type du champ doit être en **"Double"**.   

# Zone d'exclusion

***

## Fonctionnement des boutons du plugin pour l'onglet "Génération des couches"

### Bouton "Générer les pentes"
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

