![](https://image.ibb.co/b96ziH/Image_Methodologie_Wiki.png)

Sur cette page, les méthodes pour arriver à l'objectif seront vues étapes par étapes.   

La méthodologie choisie comporte cinq étapes principales qui suivent un ordre logique. La première étape consiste donc à la préparation des couches spatiales, car c’est avec ces dernières que nous allons effectuer nos analyses. Il est important d’avoir les données les plus à jour pour votre site d'étude. Ensuite, il faut déterminer les critères avec des facteurs facilitants et des contraintes pour élaborer les meilleurs options d’aménagement. Après vient la détermination du poids pour chaque critère car ils n'ont pas tous une importance égale. Ce qui nous amène à l’étape de la détermination des sentiers potentiels avec les analyses multicritères pour nous conduire finalement à la création des produits finaux ainsi que de leur validation. En ce qui concerne la troisième étape, elle est divisée en deux sous-étapes. La première sous étape consiste à utiliser la méthode AHP afin de pondérer les critères. La deuxième sous étape réside à créer une carte de potentialité.

`Insérer l'image du schéma méthodologique` 



# Prétraitement des données et choix des critères
Tour d'abord, pour élaborer des corridors potentiel de sentier pédestre, il faut des données. Les données qui vont y être présentées sont majoritairement "ouverte". Voici donc une description des données offertes pour chacun des critères jugés important pour le projet.

## Drainage
Ce que signifie le drainage: Le temps que prend l'eau pour pénétrer dans le sol. Plus ce temps est long, plus le drainage est mauvais. De nombreux paramètres conditionne le drainage. En effet, la topographie joue un rôle important car selon (l'orientation et l'inclinaison de la pente) car plus la pente est abrupte, moins le drainage va être possible. (Thé glacé) tandis qu'avec une pente faible, le drainage sera plus facile. De plus, un versant nord

`In general, for the northern hemisphere, south-facing slopes receive more sunlight and become more xeric and warmer, supporting drought-resistant vegetation and less conducive for tree growth, while north-facing slopes retain moisture and are cold and humid, supporting moisture-loving plants. https://www.sciencedirect.com/science/article/pii/S0140196315001378` 

Il est possible de déterminer les types de drainage qui se trouvent sur le site d'étude avec des données à références spatiales. Toutefois, dépendamment de l'emplacement du site d'étude, ce ne seront pas les mêmes données qui seront utilisées. En effet, l'IRDA propose des données très détaillées pour le drainage dans des sites agricoles. Cependant, en milieu forestier, les codes inclus dans les attributs des cartes écoforestière du 4e inventaire seront plus précis.    
### Téléchargement des données
**IRDA**   
* On vérifie ce que l'IRDA offre pour le site d'étude. Les données vectorielles de l'IRDA sont payantes. Cependant, les données matricielles sont disponibles gratuitement. Pour ce faire, il faut téléchargée les données en format KML à l'adresse suivante:  [Téléchargement](https://www.irda.qc.ca/fr/outils-et-services/informations-sur-les-sols/etudes-pedologiques/feuillets-cartographiques/)   
* Le document expliquant les données se télécharge à l'adresse suivante : [Téléchargement](https://www.irda.qc.ca/assets/documents/Publications/documents/gagne-et-al-2013_rapport_classement_sols_mineraux_groupes_hydro.pdf)    

**Écoforestière**
* Si les codes de l'IRDA n'offre pas une classification précise pour votre site d'étude, il faut alors se pencher sur les données présente dans la carte écoforestière. Les données peuvent être téléchargées à cette adresse. [Téléchargement](Ajouter l'adresse de la carte écoforestière).   

## Peuplements forestiers
La carte écoforestière permet d'avoir accès à plein de donnée intéressante pour l'élaboration d'un sentier.
Les données du 4e inventaire peuvent être téléchargée en format vectoriel ici: [Téléchargement](Ajouter l'adresse de la carte écoforestière).      
Le document explicatif peut être retrouvé ici: [Téléchargement](https://www.mffp.gouv.qc.ca/forets/inventaire/pdf/norme-stratification.pdf)   

## Dépôt de surface
Les informations de dépôts de surface peuvent provenir de deux sources gratuites. La première est dans les cartes écoforestières. La deuxième provient de cartes de dépôts de surface sur le FTP du MFFP. Les résultats obtenus sont semblables à ce qui se retrouvaient dans la carte écoforestière. Veuillez comparer vos données et prenez la source qui est le plus détaillé pour votre territoire.
Les données des dépôts de surface peuvent être téléchargée ici:   
Le document explicatif des codes peut être retrouvé ici: [Téléchargement](https://www.mffp.gouv.qc.ca/forets/inventaire/pdf/norme-stratification.pdf)   

## Pentes
Afin de calculer les pentes pour le site d'étude, il est nécessaire de posséder une modèle numérique de terrain (MNT). Il peut être téléchargé à plusieurs endroits. Voici les sources principales avec une description de la donnée.   

**Canada Ouvert**   
Le ministère de Ressources naturelles Canada offre des données MNT de haute précision avec la technologie LiDAR. Il existe à cet endroit un index en format KML afin de visualiser où sont les données disponibles. [Téléchargement](https://ouvert.canada.ca/data/fr/dataset/957782bf-847c-4644-a757-e383c0057995)


# Détermination des critères

## Pour notre APP, voici la liste des critères retenus;
**Orientation** du versant avec le MNT. Versant nord = moins bon.   
**Drainage:** Vérification de la carte de l'IRDA avec les codes Cansis. Vérification avec la carte des dépôts de surfaces. Carte écoforestière 4e inventaire.   
**Pente:** Pente directionnel. Lieux d'intérêts.   
**Cours d'eau:** Contraintes: Zone inondable (10m et moins). Lieux d'intérêt si près (11m et plus).     
**Érosion:** Principe de USLE.   
**Habitats des espèces vulnérables:** Contrainte. Mettre une zone tampon de X mètre.   
**Aménagement anthropique:** Contrainte. Mettre une zone tampon de X mètre.   
**Type de végétation:** Visite de multiples types. Attrait.   
**Milieu humide:** zone tampon de x mètres.   
**Lac:** Contrainte totale    

**Gravière:** Trouver une façon de spotter les places où il y aurait des gravières. Relevé terrain.   



Une fois que les critères ont été déterminé, il faut maintenant les pondérer. Dans cette première section, la méthode AHP va être expliqué avec un exemple qui touche à l'élaboration d'un sentier.




# AHP
> Faire une description de la méthode

AHP pour _Analytic Hierarchy Process_ est une méthode de comparaison par paires. Cela permet donc de cibler les critères qui ont une plus grande importance pour l'objectif ([Saaty, 1990](https://github.com/ESGALE/Wiki-Guide/wiki/R%C3%A9f%C3%A9rences#ahp)). Afin d'appliquer cette méthode de comparaison par paires, il faut suivre trois étapes ([Malczewski et Rinner, 2015](https://github.com/ESGALE/Wiki-Guide/wiki/R%C3%A9f%C3%A9rences#ahp)).

> Une fois la description globale écrite, il faut expliquer comment faire pour l'utiliser

## Évaluation de chacun des critères
Dès que les critères pour atteindre l'objectif ont été choisit, il faut leur attribuer un poids. Ce poids va être déterminé en réalisant une comparaison par paire (critère 1 vs critère 2). Tout d'abord, il faut créer la matrice originale qui consiste à insérer les critères dans un tableau comme l'image ci-dessous.
* Insertion de la matrice originale
![](https://image.ibb.co/h6unZR/g33.png)   
> Matrice originale

Dans cette exemple, neuf critères ont été choisit pour déterminer les meilleurs zones de sentiers pédestres.   
Une fois la matrice originale complétée, il faut définir les priorités pour chacun des critères. Afin de rendre cette tâche plus facile, il existe une matrice des priorités indiquant le degré d'importance qu'un critère peut avoir face d'un autre **(Glavez et al., 2015 ; Caillet, 2003 ; Turcksin et al., 2011)**

> Insertion de la matrice des priorités

Avec l’aide de ce tableau, il est maintenant plus facile de faire la comparaison entre les paires. Pour ce faire, la matrice originale doit être complétée. 

> Insertion de la matrice originale complété

Cette matrice sert à évaluer les critères entre eux, qui servira à leur donner un poids pondéré. Cette matrice se remplit en comparant les critères dans les rangées avec les critères dans les colonnes. Afin de bien cerner la façon de procéder, voici quelques exemples. 
* Comparons le sol bien drainé (rangée) avec le sol bien drainé (colonne). Comme on peut le voir dans la matrice originale complété, leur importance est égale, car il s’agit du même critère. Il en est de même pour l’entièreté de la diagonale.
* Si l’on compare le sol bien drainé (rangée) avec le sol mal drainé (colonne), une valeur de trois a été appliquée, car il faut accorder plus d’importance à un sol bien drainé qu’à un sol mal drainé.
*  Il faut faire de même pour chaque case du tableau au-dessus de la diagonale. Les valeurs en dessous de la diagonale sont en fait la réflexion des valeurs au-dessus. Par exemple, le sol mal drainé (rangée) face au sol bien drainé (colonne) est un tiers, car le contraire a été évalué à trois. Pour que cette matrice soit complète, il ne reste plus qu’à faire le total des colonnes.

## Normalisation du poids des critères
Cette matrice a pour objectif de déterminer le poids réel des critères définis plus tôt ainsi que l’indice lambda qui va servir à déterminer si la pondération de la matrice originale est cohérente. Pour ce faire, une multitude d’étapes structurées doivent être réalisées afin de bien la compléter.
> Insertion de la matrice normalisée

* Pour pondérer les critères, il suffit de prendre la valeur indiquée dans la matrice originale et de la diviser par son total. Dans ce cas-ci, la valeur pondérée du sol bien drainé face au sol bien drainé est obtenue en divisant sa valeur (1) par le total de la colonne (6,41) (1 / 6,41=0,16).
* Une fois que l’ensemble des critères a été pondéré, la prochaine étape consiste à faire la **sommation des rangées (Somme des rangs)**. Donc, pour le critère du sol bien drainé, le résultat est obtenu en additionnant les neuf valeurs de la rangée du sol bien drainé (0,16 +0,22 +0,17 +0,12 +0,19 +0,15 +0,17+, 023 +0,17=1,56). 
*  Par la suite, le **nombre de critères** doit être inscrit au tableau. Dans ce cas-ci, neuf critères sont présents, donc un neuvième doit être inscrit à l’entièreté de la colonne.

## Vérification de la cohérence du poids des critères
Par la suite, c’est à cette étape-ci que le poids réel de chaque critère est obtenu. 
*  Pour ce faire, une multiplication de la **somme des rangées** par le **nombre de critères** doit être faite. Par exemple, pour le sol bien drainé, le poids est calculé ainsi (1,56 × 0,11). 
* Insertion du tableau RCI





> Pour AHP, est-ce que je montre des sites internet qui font cette méthode presque automatiquement comme vu l'an passé?






# Création de la matrice de potentialité

## Méthode pour la pente en pourcentage
1. Intégrer le MNT dans QGIS
2. Avec l’outil R.Slope.Aspect
* Mettre en pourcentage
* Cocher seulement le traitement Slope
`Donne le raster “Slope”`   
> INSÉRER UNE IMAGE DE LA FENÊTRE DES MANIPULATIONS DE QGIS
3. Raster Calculator
* Pour 0 à 3%
`“Slope” <= 3 Donne “Slope3”`
* Pour 4 à 40% `“Slope” <= 40 Donne “Slope40”`
* “Slope40” - “Slope3” `Donne “Slope3_40”`
* Pour 40 et plus `“Slope” <= 1085 Donne “Slope1085” | “Slope1085” - “Slope40” Donne “Slope40_1085”`
5. `Mettre la valeur des trois Raster résultants avec la valeur que AHP donne

## Méthode pour le drainage
1. Intégrer la donnée écoforestière   
`Selon la carte écoforestière, la valeur “CL_DRAI” correspond au drainage.`
2. Ajuster les classes de drainage   
`Les codes 0-1 signifie un bon drainage = 1`    
`Les codes 2-3-4 signifie un drainage correcte = 2`   
`Les codes 5-6 signifie un drainage mauvais = 3`   
`Les codes 9 siginifie de la présence d’eau`   
* Créer un nouveau champs Drain dans la table attributaire (nombre entier)
3. Faire une donnée matricielle avec la donnée vecteur
* Polygon vers raster avec le nouveau champs Drain (Threshold de 3000)
4. Raster Calculator
* Pour les valeurs à enlever `RasterForet <= 0 OR RasterForet => 9 Donne RF0to9`
* Pour les valeurs de drainage bon `RasterForet = 1 Donne RF1`
* Pour les valeurs de drainage mésique `RasterForet = 2 Donne RF2`
* Pour les valeurs de drainage mauvais `RasterForet = 3 Donne RF3`   
5. Mettre la valeur des Raster résultants avec la valeur que AHP donne



# PROMETHEE
> Faire une description de la méthode

La méthode PROMETHEE est une méthode de surclassement et de comparaisons par paires. Une notion importante de cette méthode est de pouvoir utiliser différents types d'unités de mesure quantitatives et qualitatives sans devoir unifier un quelconque code.

# ELECTRE
bla bla bla   

# Analyse des Graphs
bla bla bla   
***

----- [Page précédente](https://github.com/ESGALE/Wiki-Guide/wiki/Introduction-du-Wiki) ----- [Revenir en haut de la page](https://github.com/ESGALE/Wiki-Guide/wiki/Page-des-m%C3%A9thode-Avant) ----- [Page suivante]
(https://github.com/ESGALE/Wiki-Guide/wiki/R%C3%A9f%C3%A9rences) -----