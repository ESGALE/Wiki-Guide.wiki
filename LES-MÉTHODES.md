
***

![](https://image.ibb.co/fPuo27/image3738.png)

***
La méthodologie élaborée pour la mise en place de sentiers de randonnée pédestre comporte cinq étapes principales séquentielles. La première étape implique l’identification des facteurs environnementaux pertinents pour guider l’exercice d’aménagement de corridors. La deuxième étape vise à l’acquisition des couches spatiales requises et à les uniformiser (c’est-à-dire projection uniforme, usage de résolutions compatibles, division des critères en états adaptés pour l’analyse, etc.). La troisième étape consiste à établir le poids de chaque critère pour déterminer leur importance relative dans la production d’une couche de potentialité. Cette étape est subdivisée en deux sous-étapes : (1) l’application de la méthode d’analyse multicritère AHP pour mettre en œuvre la pondération des critères et (2) la production d’une carte de potentialité. La quatrième étape de la méthode établit des corridors de sentiers potentiels entre des points de raccordements à l’aide d’une analyse de chemin de moindre coût. La cinquième et dernière étape valide les résultats obtenus à l’aide d’une vérification sur le terrain, servant à confirmer la véracité des produits finaux. La méthodologie résulte en l’identification des critères, des contraintes et des zones d'exclusions, la création d’une matrice d’analyse multicritère, d’une couche spatiale de potentialité des sentiers et aussi de corridors potentiels qui seront validés par des visites terrain.  

# SCHÉMA MÉTHODOLOGIQUE

![](https://i.imgur.com/UFjfZng.jpg)

# 1. Détermination des facteurs environnementaux ![](https://i.imgur.com/kEwZA9r.png) 
Les facteurs environnementaux comportent des critères, des contraintes et des zones d’exclusions qui sont tous utiles à l’analyse. Pour débuter, les critères sont les facteurs environnementaux qui sont pondérés pour être pris en considération dans l’analyse multicritère. Ces critères fournissent un apport positif dans l’élaboration de la matrice de potentialité. Les contraintes représentent des éléments limitants, mais tout de même accessibles à l’aide d’une pondération fixe. Les contraintes sont aussi prises en compte dans le calcul de la potentialité et mis en relation avec les critères, mais selon une contribution négative. Enfin, les zones d’exclusion sont des zones à retirer de l’analyse où il n’est pas permis d’y installer un sentier.

La détermination des [critères](https://github.com/ESGALE/Wiki-Guide/wiki/D%C3%A9termination-des-facteurs-environnementaux#crit%C3%A8res) s’est inspirée de ce qui se retrouvait dans divers ouvrages du domaine. De plus, plusieurs consultations avec nos partenaires ont permis d’ajuster la liste de critères. Cette liste finale se décompose en deux catégories. La première catégorie contient les critères reliés au milieu physique, soit l’intensité de la [pente](https://github.com/ESGALE/Wiki-Guide/wiki/D%C3%A9termination-des-facteurs-environnementaux#pente) et la classe de [drainage](https://github.com/ESGALE/Wiki-Guide/wiki/D%C3%A9termination-des-facteurs-environnementaux#drainage). Chacun de ces critères comporte trois états. La deuxième catégorie contient les critères affectant l’intérêt du marcheur, c’est-à-dire la [proximité de cours d'eau permanent](https://github.com/ESGALE/Wiki-Guide/wiki/D%C3%A9termination-des-facteurs-environnementaux#proximit%C3%A9-des-cours-deau-permanents), les [écotones forestiers](https://github.com/ESGALE/Wiki-Guide/wiki/D%C3%A9termination-des-facteurs-environnementaux#%C3%89cotones-forestiers) et les [points d'intérêts](https://github.com/ESGALE/Wiki-Guide/wiki/D%C3%A9termination-des-facteurs-environnementaux#proximit%C3%A9-des-points-dint%C3%A9r%C3%AAts). En complément, nous avons considéré trois [contraintes](https://github.com/ESGALE/Wiki-Guide/wiki/D%C3%A9termination-des-facteurs-environnementaux#contraintes), les cours d’eau permanents et intermittents ainsi que les pentes extrêmes. D’autres critères ou contraintes potentiels n’ont pu être retenus en raison des limites de disponibilité et de qualité des données. C’est le cas de l'érodibilité du sol et de la pente directionnelle qui sont des facteurs environnementaux connus et significatifs, mais qui ne peuvent pas être représentés fidèlement à partir des données spatiales disponibles. Ensuite, les [zones d’exclusion](https://github.com/ESGALE/Wiki-Guide/wiki/D%C3%A9termination-des-facteurs-environnementaux#zones-dexclusion) contiennent des lacs, des milieux humides et/ou des habitats d’espèces susceptibles d’être désignées comme menacées ou vulnérables. Cela fait un total de trois critères divisés en neuf états, trois contraintes et trois types de zones d’exclusion.

![](https://i.imgur.com/DLHiSiH.png)
> Résumé des facteurs environnementaux pour les critères, les contraintes et les zones d'exclusion

# 2. Données et leurs prétraitements ![](https://i.imgur.com/kEwZA9r.png) 
La planification de futurs sentiers pédestres nécessite plusieurs données géospatiales de différentes sources. La méthodologie nécessite un MNT LiDAR, des cartes écoforestières du 4e inventaire en format vectoriel, une zone d’étude en format vectoriel ainsi que des points d’intérêts. Ces derniers peuvent être identifiés durant des prospections sur le terrain. De plus, les zones d’exclusion doivent eux aussi être en format vectoriel.

## 2.1 Prétraitements liés au MNT
Un MNT, produit à l’aide de relevés LiDAR, a été employé à la base de plusieurs des analyses du projet. Ce MNT servait à produire une matrice d’intensité de la pente ainsi que les cours d’eau. <br><br>
**Téléchargement des données** <br>

Les MNT LiDAR peuvent être téléchargés gratuitement depuis différentes sources. <br>
Fédéral : https://ouvert.canada.ca/data/fr/dataset/957782bf-847c-4644-a757-e383c0057995 
Provincial (Québec) : https://www.donneesquebec.ca/recherche/fr/dataset/produits-derives-de-base-du-lidar 


### Pente
Le premier traitement pour déterminer la pente a nécessité l’application d’un filtre de moyenne sur le MNT afin d’accroître son uniformité. Par la suite, le MNT a dû être converti en une matrice d’intensité de la pente. Cette conversion a été effectuée à l’aide de l’outil « Pente » du logiciel QGIS de façon à obtenir une matrice d’intensité de la pente en pourcentage. Les pentes ont ensuite été regroupées en états (tableau 6) et celles supérieures à 40% ont été catégorisées comme étant des contraintes. <br> Pour plus d’information sur la façon de procéder, cliquez sur ce [lien](https://github.com/ESGALE/Wiki-Guide/wiki/M%C3%A9thode-Pente). <br>

### Cours d'eau
La première étape de ce prétraitement consistait à lisser les trous et les pics du MNT. Cela permettait d'éviter la formation de cuvettes qui pourrait affecter les calculs d’écoulement de l’eau. La fonction « Fill sinks » de SAGA GIS, qui est implémentée dans QGIS, permet de corriger ce problème. La deuxième étape de ce prétraitement servait à ordonner le réseau hydrographique. Pour y arriver, l’outil « Strahler Order » de SAGA GIS a dû être employé. Cet outil sert à classifier le réseau hydrographique selon la hiérarchisation de Strahler, en attribuant un ordre d’importance à chaque segment du réseau, 1 étant le plus faible ordre. Lorsque deux branches du même ordre se rejoignent, l’ordre est augmenté de un. Si deux branches d’ordres différents se rejoignent, l’ordre le plus important est conservé. Ces ordres ont servi à les classer selon leur aire de drainage sur le terrain, donc soit permanent ou intermittent pour notre méthodologie. La classification s’effectuait en comparant les résultats obtenus avec des données de référence telles que les cours d’eau de la Base de données topographique du Québec (BDTQ). Pour cette zone d’étude, les cours d’eau permanents avaient un ordre de 9, 10 et 11, et les cours d’eau intermittents de 7 et 8. Les ordres sélectionnés devaient être convertis en lignes. La troisième étape de ce prétraitement servait à délimiter l’étendue de la zone inondable des cours d’eau. Ainsi, une zone tampon de 10 m de rayon s’appliquait pour les cours d’eau permanents et de 5 m pour les cours d’eau intermittents. Aussi, une zone tampon de 5 m a été ajoutée à celle des cours d’eau permanents afin de créer la zone d’intérêt à proximité des cours d’eau. <br>
Pour plus d’information sur la façon de procéder, cliquez sur ce [lien](). <br>

## 2.2 Prétraitements liés à la donnée écoforestière
Les données vectorielles du 4e inventaire écoforestier du Québec méridional ont été utilisées en raison de la quantité importante d’informations fournies. Un total de quatre feuillets cartographiques étaient nécessaires afin de couvrir cette zone d’étude (31H01NO, 31H01SO, 31H02NE et 31H02SE). Ces feuillets se devaient donc d’être combinés. Seuls les classes de drainage et les groupes d’essences ont été utilisés. Le premier prétraitement consistait à créer des états de drainage. Le deuxième prétraitement nécessitait de déterminer l'emplacement des écotones. <br><br>
**Téléchargement des données** <br>

La donnée écoforestière peut être téléchargée sur le site du MFFP (Québec). <br>
https://www.donneesquebec.ca/recherche/fr/dataset/carte-ecoforestiere-avec-perturbations 

### Drainage
Les données écoforestières vectorielles ont été converties en raster en ne conservant que le champ de classes de drainage « CL_DRAI » comme attribut. Les classes de drainage ont ensuite été regroupées en plusieurs états et les lacs ont été classifiés comme zone d’exclusion.<br>
Pour plus d’information sur la façon de procéder, cliquez sur ce [lien](https://github.com/ESGALE/Wiki-Guide/wiki/M%C3%A9thode-Drainage). <br>

### Écotone
Il fallait d'abord regrouper les polygones forestiers partageant des caractéristiques similaires pour le marcheur. Pour cela, un filtre dans la table attributaire était appliqué afin de regrouper les polygones en fonction du principal peuplement forestier. La première étape consistait à créer un nouveau champ de type texte avec seulement deux caractères. Il fallait ensuite remplir celui-ci avec les valeurs du champ « GR_ESS » (peuplement forestier). Seuls les deux premiers caractères ont été conservés. De cette manière, uniquement l’essence forestière principale se retrouvait transférée. La deuxième étape servait à unifier les polygones adjacents en effectuant un dissolve sur ce nouvel attribut. Pour terminer, la couche écoforestière a dû être convertie en lignes avec l’outil « Polygon to line » tout en lui appliquant une zone tampon de 5 m de rayon. <br>
Pour plus d’information sur la façon de procéder, cliquez sur ce [lien](). <br>


## 2.1 Drainage
Le drainage constitue un autre critère important pour la mise en place des sentiers. Parmi les données disponibles, les cartes écoforestières procurent le meilleur estimé spatial disponible. Les plus petits polygones d’informations sur le drainage dans une carte écoforestière possèdent une superficie de 4 ha (MFFP, 2015).

Il est possible de déterminer les types de drainage qui se trouvent sur le site d'étude avec des données à références spatiales. Toutefois, dépendamment de l'emplacement du site d'étude, ce ne seront pas les mêmes données qui seront utilisées. En effet, l'IRDA propose des données très détaillées pour le drainage dans des sites agricoles. Cependant, en milieu forestier, les codes inclus dans les attributs des cartes écoforestière du 4e inventaire seront plus précis.    
### Téléchargement des données
**IRDA**   
* On vérifie ce que l'IRDA offre pour le site d'étude. Les données vectorielles de l'IRDA sont payantes. Cependant, les données matricielles sont disponibles gratuitement. Pour ce faire, il faut téléchargée les données en format KML à l'adresse suivante:  [Téléchargement](https://www.irda.qc.ca/fr/outils-et-services/informations-sur-les-sols/etudes-pedologiques/feuillets-cartographiques/)   
* Le document expliquant les données se télécharge à l'adresse suivante : [Téléchargement](https://www.irda.qc.ca/assets/documents/Publications/documents/gagne-et-al-2013_rapport_classement_sols_mineraux_groupes_hydro.pdf)    

**Écoforestière**
* Si les codes de l'IRDA n'offre pas une classification précise pour votre site d'étude, il faut alors se pencher sur les données présente dans la carte écoforestière. Les données peuvent être téléchargées à cette adresse. [Téléchargement](Ajouter l'adresse de la carte écoforestière).   

## 2.2 Peuplements forestiers
Il est aussi important pour le marcheur d’avoir une diversité de peuplement au cours de sa randonnée, pour la rendre plus intéressante. Grâce aux cartes écoforestières, il est possible de déterminer les zones de transitions entre les peuplements, soit les écotones dans la zone à l’étude.
### Téléchargement des données
Les données du 4e inventaire peuvent être téléchargée en format vectoriel ici: [Téléchargement](Ajouter l'adresse de la carte écoforestière).      
Le document explicatif peut être retrouvé ici: [Téléchargement](https://www.mffp.gouv.qc.ca/forets/inventaire/pdf/norme-stratification.pdf)   

## 2.3 Pentes
Le critère le plus important pour l’aménagement de sentiers de randonnée pédestre est la pente. Le modèle numérique de terrain (MNT) constitue la donnée privilégiée pour estimer la pente. L’inclinaison de versant fournie par un MNT de résolution disponible par les cartes provinciales (20 m) n’apporte pas assez de précision pour l’utiliser efficacement. Beaucoup de détails importants pour l’aménagement des sentiers passent inaperçus à cette résolution. Dans notre cas, le MNT de la zone test avait une précision de 1 m horizontalement. Cette résolution fournit une précision suffisante pour détecter les variations sur le terrain (Bouroubi, 2018). 
Afin de calculer les pentes pour le site d'étude, il est nécessaire de posséder une modèle numérique de terrain (MNT). Il peut être téléchargé à plusieurs endroits.
### Téléchargement des données  

**Canada Ouvert**   
Le ministère de Ressources naturelles Canada offre des données MNT de haute précision avec la technologie LiDAR. Il existe à cet endroit un index en format KML afin de visualiser où sont les données disponibles. [Téléchargement](https://ouvert.canada.ca/data/fr/dataset/957782bf-847c-4644-a757-e383c0057995)

## 2.4 Proximité des cours d'eau
La proximité des cours d’eau influence aussi l’établissement de corridors d’aménagement de sentier. Il est ainsi préférable d’aménager des chemins à proximité des cours d’eau permanents dans l’objectif d’offrir une expérience plus agréable au marcheur. Ces cours d’eau sont déterminés à l’aide du MNT.

## 2.5 Autres données
Il est aussi important de prendre en compte les facteurs pouvant limiter l'établissement de corridors de sentier potentiel. Parmi ceux-ci, on retrouve des contraintes physiques comme l’hydrographie et des contraintes écologiques telle que des zones de conservation (Brisson, 2018). En ce qui concerne l’hydrographie, les cours d’eau doivent être traversés par les corridors de sentiers pédestres le moins souvent possible afin de diminuer l’impact des marcheurs sur l’écosystème environnant. Dans notre cas, les zones de restrictions écologiques sur notre site d’étude regroupent les milieux humides, les habitats d’espèces à statut et les zones de recherche (Brisson, 2018). Il est important de localiser ces zones afin de limiter l'impact des sentiers sur celles-ci.

**Milieux humides**   
Les milieux humides sont des éléments qu'il faut considérer comme zone de à éviter. En premier lieu, il est possible de consulter les cartes de milieux humides de Canards illimités à l'adresse suivante: [ici](http://ducksunlimited.maps.arcgis.com/apps/MapTools/index.html?appid=77c2d088f93d44a1b2ef3edaf030ec30&extent=-77.5327,44.1868,-66.6563,48.9195).

## 2.6 Site d'étude
LSDE veut développer des sentiers dans la RNMV, qui compte plus de 6 900 ha, entre Sutton et Bolton. Avec plus de 20 km de sentiers ouverts au public depuis 2009 et qui rejoignent un réseau global de 135 km, le site est situé dans la région administrative de l’Estrie. Ce site, qui ne fait que 3,5 km², représente une petite portion de la RNMV. Cette réserve naturelle est le plus vaste territoire protégé en terres privées au Québec et s’étend sur presque 70 km² avec la protection récente du secteur Sutton par Conservation de la Nature Canada. Elle fait partie intégrante de la chaîne des Appalaches, qui part de la Gaspésie jusque dans l’Alabama aux États-Unis, s’étendant sur plus de 2 400 km de long. La RNMV forme un des segments des Appalaches, et forme un corridor important dans la région entre différents monts, dont certains des plus hauts sommets du sud du Québec tel que le mont Sutton à 950 m d’altitude.

La réserve se donne le mandat d’informer les marcheurs sur la faune et la flore, c’est pour cela que des panneaux d’interprétation dans les sentiers ont été installés. On peut se renseigner sur la richesse de la nature environnante, dont les couleuvres et les salamandres, très présentes dans cette région, qui sont des espèces en situation précaire. Il y a huit espèces fauniques dans cette situation et douze espèces floristiques. De plus, la réserve comporte une grande diversité d’essences d’arbres qui est un élément important pour l’élaboration des chemins pédestres. En effet, on y retrouve quatre espèces d’érables (sucre, rouge, de Pennsylvanie et à épis), trois espèces de bouleaux (jaune, blanc et gris) et plus de 35 espèces de fougères (RNMV, 2017). Le domaine bioclimatique est celui de l'érablière à tilleul. La flore est diversifiée, mais plusieurs espèces atteignent la limite septentrionale de leur aire de distribution comme le tilleul d'Amérique, le frêne d'Amérique, l'ostryer de Virginie et le noyer cendré. La distribution des chênaies rouges et les précipitations permettent de distinguer deux sous-domaines : l'un dans l'ouest, qui est plus sec, l'autre dans l'est, où les précipitations sont plus abondantes qui est le cas pour notre zone à l’étude (MFFP, 2018). Le territoire de notre zone est majoritairement occupé par de la forêt comme on peut voir sur la carte.

Les variables climatiques en 2017 dans la région de Sutton sont disponibles à partir du site d’Environnement et ressources naturelles Canada. Une température moyenne de 6,9°C s’est fait ressentir avec un maximum de 31°C et un minimum de -26,5°C. Un total de 1066 mm de pluie a été observées pendant cette année. De plus, un total de 327 cm de neige est tombé en 2017.

![](https://i.imgur.com/Ib9DxJj.jpg)

# 3. Matrice de potentialité ![](https://i.imgur.com/kEwZA9r.png) 
Une fois que les critères ont été déterminé, il faut maintenant les pondérer. Dans cette première section, la méthode AHP va être expliqué avec un exemple qui touche à l'élaboration d'un sentier.
Deux grandes étapes doivent être complétées afin de délimiter les corridors potentiels. **La première** consiste à pondérer chaque facteur facilitant et contraintes avec un tableau AHP. **La deuxième** sert à créer une matrice de potentialité selon les critères définis plus tôt avec AHP. <br>

## 3.1 AHP
Pour la première étape, il est nécessaire d'utiliser la méthode AHP pour y arriver. Si vous n'êtes pas familier avec cette méthode, [ce lien permet de connaitre les étapes.](https://github.com/ESGALE/Wiki-Guide/wiki/AHP-(Analytic-Hierarchy-Process)) N'oubliez pas de vérifier la cohérence dans votre pondération afin d'avoir des résultats logiques.

## 3.2 Création de la matrice de potentialité
Trois étapes sont nécessaires afin de créer la matrice de potentialité. En effet, il faut tout d’abord faire un prétraitement sur les données afin qu’ils correspondent aux critères de AHP. Deuxièmement, il faut attribuer la valeur obtenue par la méthode AHP aux différentes couches de données. Finalement, il faut additionner ces couches afin d’avoir la résultante, soit la matrice de potentialité. 

### 3.2.1 Méthode pour la pente en pourcentage
En ce qui concerne ce critère, il faut utiliser le MNT afin de créer les pentes en pourcentage et de les classifier selon les différentes classes qui sont présente dans la matrice AHP. Par la suite, il faut leur associer la pondération déterminé avec AHP. [Cliquez ici afin de connaitre les étapes.](https://github.com/ESGALE/Wiki-Guide/wiki/M%C3%A9thode-Pente) <br>

### 3.2.2 Méthode pour le drainage
Ce critère se trouve dans la donnée écoforestière. Les codes de drainages doivent être divisés afin de les classifier selon les différentes classes qui sont présente dans la matrice AHP. Ensuite, il faut leur attribuer la pondération déterminé par la méthode AHP. [Cliquez ici afin de développer les étapes.](https://github.com/ESGALE/Wiki-Guide/wiki/M%C3%A9thode-Drainage) <br>

### 3.2.3 Intérêt du marcheur
Intégrer texte du rapport

### 3.2.4 Les contraintes
Intégrer texte du rapport

# 4.Détermination des corridors potentiels ![](https://i.imgur.com/kEwZA9r.png) 
Cette partie consiste à faire des itérations de chemins de moindre coût entre des points d'intérêts à partir de la matrice de potentialité générée précédemment. Cette étape peut être longue et complexe lorsque faite manuellement. C'est pourquoi celle-ci est comprise dans un plugin. Pour les besoins de l'exercice, la méthode manuelle et automatisée seront présentées.

Allez sur le lien suivant pour voir le processus complet, étape par étape [ici](https://github.com/ESGALE/Wiki-Guide/wiki/M%C3%A9thode-Analyse-de-moindre-co%C3%BBt).

## 4.1 Intégrer les points d'intérêts
Les corridors vont être tracés en calculant le chemin de moindre coût entre des points d'intérêts. Pour cela, il faut tout d'abord avoir en sa possession quelques endroits où l'on souhaite faire passer les sentiers finaux.
## 4.2 Générer une matrice de coût cumulatif
Il faut à présent générer une matrice de coût cumulatif pour être en mesure d'évaluer le coût de déplacement pour chaque pixel. Pour cela, il faut utiliser l'algorithme "r.cost.points" de GrassGIS, qui est intégré dans QGIS. Cette matrice servira dans l'analyse du chemin de moindre coût à la prochaine étape.
## 4.3 Créer le chemin de moindre coût
Le chemin de moindre coût se génère en reliant les deux points d'intérêts définis précédemment et à partir de la matrice de coût cumulatif nouvellement créée. L'algorithme "Least Cost Path" de SagaGIS sert à générer le chemin de moindre coût.
## 4.4 Itérer le processus
Les étapes précédentes ont l'inconvénient de ne générer qu'un seul chemin de moindre coût. Pour corriger cette limitation, il faut exécuter plusieurs itérations. La méthode est simple. Il faut d'abord créer une zone tampon sur le chemin de moindre coût et d'y mettre un poids supplémentaire. Ce poids est ensuite ajouté à la matrice de potentialité originale. Il suffit ensuite de refaire les étapes de **4.2 à 4.4** jusqu'à obtenir le nombre de chemins désirés.