
***

![](https://image.ibb.co/fPuo27/image3738.png)

***
La méthodologie choisie comporte cinq étapes principales qui suivent un ordre logique. La première étape **(1)** consiste donc à déterminer les critères pour élaborer des sentiers pédestres. Pour vous aidez, une section références est disponible directement sur ce wiki. La deuxième étape **(2)** sert à la préparation des couches spatiales, car c’est avec ces dernières que nous allons effectuer nos analyses. Il est important d’avoir les données les plus à jour pour votre site d'étude. La troisième étape **(3)** détermine le poids pour chaque critère car ils n'ont pas tous une importance égale. À partir de cette pondération, il sera possible de créer une matrice de potentiel d'aménagement. Ce qui nous amène à l’étape quatre **(4)** qui consiste de relier les points d'intérêt afin de créer des corridors de sentiers potentiels avec un outil de moindre coûts grâce à la matrice de potentialité. Finalement l'étape cinq **(5)** conduit à la création des corridors finaux ainsi que de leur validation. 
## SCHÉMA MÉTHODOLOGIQUE

![](https://image.ibb.co/ig2KUn/Sch_ma2018v3.jpg)

# Choix des critères
> Qu'est-ce qu'on intègre dans cette section?

# 2. PRÉTRAITEMENT DES DONNÉES
Tour d'abord, pour élaborer des corridors potentiel de sentier pédestre, il faut des données. Les données qui vont y être présentées sont majoritairement "ouverte". Voici donc une description des données offertes pour chacun des critères jugés important pour le projet.

## 2.1 Drainage
Ce que signifie le drainage: Le temps que prend l'eau pour pénétrer dans le sol. Plus ce temps est long, plus le drainage est mauvais. De nombreux paramètres conditionne le drainage. En effet, la topographie joue un rôle important car selon (l'orientation et l'inclinaison de la pente) car plus la pente est abrupte, moins le drainage va être possible. (Thé glacé) tandis qu'avec une pente faible, le drainage sera plus facile. De plus, un versant nord

`In general, for the northern hemisphere, south-facing slopes receive more sunlight and become more xeric and warmer, supporting drought-resistant vegetation and less conducive for tree growth, while north-facing slopes retain moisture and are cold and humid, supporting moisture-loving plants. https://www.sciencedirect.com/science/article/pii/S0140196315001378` 

Il est possible de déterminer les types de drainage qui se trouvent sur le site d'étude avec des données à références spatiales. Toutefois, dépendamment de l'emplacement du site d'étude, ce ne seront pas les mêmes données qui seront utilisées. En effet, l'IRDA propose des données très détaillées pour le drainage dans des sites agricoles. Cependant, en milieu forestier, les codes inclus dans les attributs des cartes écoforestière du 4e inventaire seront plus précis.    
### Téléchargement des données
**IRDA**   
* On vérifie ce que l'IRDA offre pour le site d'étude. Les données vectorielles de l'IRDA sont payantes. Cependant, les données matricielles sont disponibles gratuitement. Pour ce faire, il faut téléchargée les données en format KML à l'adresse suivante:  [Téléchargement](https://www.irda.qc.ca/fr/outils-et-services/informations-sur-les-sols/etudes-pedologiques/feuillets-cartographiques/)   
* Le document expliquant les données se télécharge à l'adresse suivante : [Téléchargement](https://www.irda.qc.ca/assets/documents/Publications/documents/gagne-et-al-2013_rapport_classement_sols_mineraux_groupes_hydro.pdf)    

**Écoforestière**
* Si les codes de l'IRDA n'offre pas une classification précise pour votre site d'étude, il faut alors se pencher sur les données présente dans la carte écoforestière. Les données peuvent être téléchargées à cette adresse. [Téléchargement](Ajouter l'adresse de la carte écoforestière).   

## 2.2 Peuplements forestiers
La carte écoforestière permet d'avoir accès à plein de donnée intéressante pour l'élaboration d'un sentier.
Les données du 4e inventaire peuvent être téléchargée en format vectoriel ici: [Téléchargement](Ajouter l'adresse de la carte écoforestière).      
Le document explicatif peut être retrouvé ici: [Téléchargement](https://www.mffp.gouv.qc.ca/forets/inventaire/pdf/norme-stratification.pdf)   

## 2.3 Pentes
Afin de calculer les pentes pour le site d'étude, il est nécessaire de posséder une modèle numérique de terrain (MNT). Il peut être téléchargé à plusieurs endroits. Voici les sources principales avec une description de la donnée.   

**Canada Ouvert**   
Le ministère de Ressources naturelles Canada offre des données MNT de haute précision avec la technologie LiDAR. Il existe à cet endroit un index en format KML afin de visualiser où sont les données disponibles. [Téléchargement](https://ouvert.canada.ca/data/fr/dataset/957782bf-847c-4644-a757-e383c0057995)

**Milieux humides**   
Les milieux humides sont des éléments qu'il faut considérer comme zone de à éviter. En premier lieu, il est possible de consulter les cartes de milieux humides de Canards illimités à l'adresse suivante: [ici](http://ducksunlimited.maps.arcgis.com/apps/MapTools/index.html?appid=77c2d088f93d44a1b2ef3edaf030ec30&extent=-77.5327,44.1868,-66.6563,48.9195).

## 2.4 Site d'étude
bla bla bla

## 2.5 Uniformiser les données avec la zone d'étude
Une fois que les critères ont été déterminé, il faut maintenant les pondérer. Dans cette première section, la méthode AHP va être expliqué avec un exemple qui touche à l'élaboration d'un sentier.




# 3. MODÈLE DE POTENTIALITÉ
Deux grandes étapes doivent être complétées afin de délimiter les corridors potentiels. **La première** consiste à pondérer chaque facteur facilitant et contraintes avec un tableau AHP. **La deuxième** sert à créer une matrice de potentialité selon les critères définis plus tôt avec AHP. <br><br>

## 3.1 AHP
Pour la première étape, il est nécessaire d'utiliser la méthode AHP pour y arriver. Si vous n'êtes pas familier avec cette méthode, [ce lien permet de connaitre les étapes.](https://github.com/ESGALE/Wiki-Guide/wiki/AHP-(Analytic-Hierarchy-Process)) N'oubliez pas de vérifier la cohérence dans votre pondération afin d'avoir des résultats logiques.


## 3.2 Création de la matrice de potentialité
Trois étapes sont nécessaires afin de créer la matrice de potentialité. En effet, il faut tout d’abord faire un prétraitement sur les données afin qu’ils correspondent aux critères de AHP. Deuxièmement, il faut attribuer la valeur obtenue par la méthode AHP aux différentes couches de données. Finalement, il faut additionner ces couches afin d’avoir la résultante, soit la matrice de potentialité. 

### 3.2.1 Méthode pour la pente en pourcentage
En ce qui concerne ce critère, il faut utiliser le MNT afin de créer les pentes en pourcentage et de les classifier selon les différentes classes qui sont présente dans la matrice AHP. Par la suite, il faut leur associer la pondération déterminé avec AHP. [Cliquez ici afin de connaitre les étapes.](https://github.com/ESGALE/Wiki-Guide/wiki/M%C3%A9thode-Pente) <br><br>

### 3.2.2 Méthode pour le drainage
Ce critère se trouve dans la donnée écoforestière. Les codes de drainages doivent être divisés afin de les classifier selon les différentes classes qui sont présente dans la matrice AHP. Ensuite, il faut leur attribuer la pondération déterminé par la méthode AHP. [Cliquez ici afin de développer les étapes.](https://github.com/ESGALE/Wiki-Guide/wiki/M%C3%A9thode-Drainage) <br><br>


# 4. Analyse du chemin de moindre coût
Cette partie consiste à faire des itérations de chemins de moindre coût entre des points d'intérêts à partir de la matrice de potentialité générée précédemment. Cette étape peut être longue et complexe lorsque faite manuellement. C'est pourquoi celle-ci est comprise dans un plugin. Pour les besoins de l'exercice, la méthode manuelle et automatisée seront présentées.

## 4.1 Méthode manuelle
Allez sur le lien suivant pour voir le processus complet, étape par étape [ici](https://github.com/ESGALE/Wiki-Guide/wiki/M%C3%A9thode-Analyse-de-moindre-co%C3%BBt).
### 4.1.1 Intégrer les points d'intérêts
Les corridors vont être tracés en calculant le chemin de moindre coût entre des points d'intérêts. Pour cela, il faut tout d'abord avoir en sa possession quelques endroits où l'on souhaite faire passer les sentiers finaux.
### 4.1.2 Générer une matrice de coût cumulatif
Il faut à présent générer une matrice de coût cumulatif pour être en mesure d'évaluer le coût de déplacement pour chaque pixel. Pour cela, il faut utiliser l'algorithme "r.cost.points" de GrassGIS, qui est intégré dans QGIS. Cette matrice servira dans l'analyse du chemin de moindre coût à la prochaine étape.
### 4.1.3 Créer le chemin de moindre coût
Le chemin de moindre coût se génère en reliant les deux points d'intérêts définis précédemment et à partir de la matrice de coût cumulatif nouvellement créée. L'algorithme "Least Cost Path" de SagaGIS sert à générer le chemin de moindre coût.
### 4.1.4 Itérer le processus
Les étapes précédentes ont l'inconvénient de ne générer qu'un seul chemin de moindre coût. Pour corriger cette limitation, il faut exécuter plusieurs itérations. La méthode est simple. Il suffit de  