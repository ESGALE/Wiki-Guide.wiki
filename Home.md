
<p align="center">
<img src="https://image.ibb.co/jvf3tH/Image_Acceuil_Wiki.png">
</p>

***

Ce Wiki présente les grandes étapes à suivre afin d'établir de futurs sites de sentiers pédestres potentiels à l'intérieur d'une zone d'étude prédéfinie. Pour ce faire, plusieurs outils géomatiques vont être mis à contribution. Il est question ici de l'utilisation d'un Modèle Numérique de Terrain (MNT) provenant de données collectées par LiDAR, d'analyses multicritères par la méthode AHP pour la pondération des critères importants pour la mise en place de sentiers. Il est donc primordiale d'utiliser un SIG tel que [QGIS](https://www.qgis.org/fr/site/forusers/download.html) 

Plusieurs défis doivent être relevés pour mener à bien l'objectif. Tout d'abord, nous verrons comment intégrer les données LiDAR aux autres données généralement en format vectoriel pour les traitements d'analyse spatiale. Ensuite, il faudra établir les critères de mise en place des sentiers, c'est-à-dire de définir les contraintes et les facteurs facilitants les plus significatifs pour le site à l'étude. Enfin, les données et critères seront utilisés pour établir des zones potentielles de sentiers. Pour cela, des Méthodes d'Analyse MultiCritère (MAMC) comme AHP et ELECTRE seront utilisées pour déterminer le poids de chaque critère pour finalement choisir les sentiers les plus pertinents.

Le but d'utiliser des outils géomatiques pour l'élaboration de sentiers pédestres est d'éliminer du temps sur le terrain afin d'optimiser les déplacements. En utilisant un MNT très précis (1m), il est possible de calculer la pente directionnelle, l'érosion, les cours d'eau ainsi que l'orientation des versants. De plus, en intégrant les données des cartes écoforestières du 4e inventaire, les différents peuplements de la zone ainsi que leur drainage peuvent être connus. Cependant, certaines données doivent être validées sur le terrain afin de vérifier leur véracité.

# Table des matières

* [Introduction du Wiki](https://github.com/ESGALE/Wiki-Guide/wiki/Introduction-du-Wiki)
* [Méthodes](https://github.com/ESGALE/Wiki-Guide/wiki/Les-m%C3%A9thodes)
  1. [Les données](https://github.com/ESGALE/Wiki-Guide/wiki/Les-m%C3%A9thodes#donn%C3%A9es)   
  1. [Détermination des critères](https://github.com/ESGALE/Wiki-Guide/wiki/Les-m%C3%A9thodes#d%C3%A9termination-des-crit%C3%A8res)
  2. [AHP](https://github.com/ESGALE/Wiki-Guide/wiki/Les-m%C3%A9thodes#ahp)
  3. [Promethee](https://github.com/ESGALE/Wiki-Guide/wiki/Les-m%C3%A9thodes#promethee)
  4. [Electre](https://github.com/ESGALE/Wiki-Guide/wiki/Les-m%C3%A9thodes#electre)
  5. [Analyse des graphs](https://github.com/ESGALE/Wiki-Guide/wiki/Les-m%C3%A9thodes#analyse-des-graphs)
* Exercices pratiques
  1. [Téléchargement](https://github.com/ESGALE/Wiki-Guide/releases)
* L'outil QGIS
  1. [Téléchargement](https://github.com/ESGALE/Wiki-Guide/releases)
* [Référence](https://github.com/ESGALE/Wiki-Guide/wiki/R%C3%A9f%C3%A9rences)