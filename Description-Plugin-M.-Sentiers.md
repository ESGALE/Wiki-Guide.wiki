# ![](https://i.imgur.com/cI4QNhg.png)
L'entièreté du plugin (M. Sentiers) offert sur notre page [GitHub](https://github.com/ESGALE/Wiki-Guide/releases) est décrite dans cette section. Pour que M. Sentiers fonctionne, la version 2.18.12 de QGIS doit être installée. Cette version est téléchargeable à cette [adresse](https://www.qgis.org/fr/site/forusers/download.html#). Cette [page](https://github.com/ESGALE/Wiki-Guide/wiki/Installation) vous présente les étapes à suivre afin d'installer QGIS et M. Sentiers.<br>

Le but de M. Sentiers est d'automatiser certaines manipulations afin de faciliter le travail de l'utilisateur pour arriver au résultat final, soit l'obtention de corridors potentiels pour élaborer des sentiers pédestres. ESGALE sait que les personnes qui utiliseront M. Sentiers ne seront pas toujours des experts en géomatique. C'est pour cette raison qu'une section complète a été créée sur le Wiki afin d'expliquer le fonctionnement de M. Sentiers. Cette extension se décompose en quatre onglets principaux, représentant les grandes étapes de la méthodologie.<br>

**Voici la [vidéo](https://youtu.be/knHgJJ3xYCw) qui explique le fonctionnement de M. Sentiers. <br>**
# ![](https://i.imgur.com/Y8o5D2V.png)

# ![](https://i.imgur.com/kEwZA9r.png) Trucs et astuces

### Barre de progression
Une interface interactive a été programmée (barre de progression et affichage des traitements en temps réel). Cependant, pour que cela fonctionne, l'utilisateur doit afficher l'interface graphique en premier plan sur son bureau. Si l'utilisateur ouvre une autre application (internet, courriel, etc), l'interface graphique ne sera plus interactive jusqu'à la fin du processus. Cependant, le traitement fonctionnera quand même. <br>
### Modifier l'affichage de la matrice de potentialité
Afin d'afficher un beau résultat pour la matrice de potentialité finale sur QGIS, l'utilisateur devra jouer avec les paramètres d'affichage. Pour cela, une série de manipulations devront être faites. Pour plus d'informations, veuillez cliquer sur ce [lien](https://github.com/ESGALE/Wiki-Guide/wiki/Affichage-matrice-de-potentialit%C3%A9).

### Projection
Il est primordial que toutes les couches employer au cours de l'utilisation de ce plugin partagent la même projection. De plus, le projet dans QGIS devrait aussi partager cette même projection.

### Gestion des caractères spéciaux
Pour s’assurer de ne pas causer de problème dans la méthodologie, il est très fortement recommandé d’utiliser des noms sans caractère particulier (ex : espace, accent, caractères spéciaux). Certains traitements ne supportent pas ces caractères de sorte qu’ils vont échouer à coup sûr. Nous vous suggérons de remplacer vos espaces par des _ dans l’éventualité où vous désirez distinguer des mots.

Ce qui fonctionne : _ <br>
Ce qui ne fonctionne pas : é  èâ+-*/?@

### Mise à jour manuelle des listes déroulantes
Les listes déroulantes se trouvant dans des tableaux ne mettent pas les couches à jour automatiquement. Pour cela, il suffit de modifier le nombre de couches à utiliser à l'aide de la boîte à numéros pour tout mettre à jour le contenu de la liste. 

# ![](https://i.imgur.com/kOWE12p.png)
> Exemple de liste déroulante dans un tableau

### Gestion des fichiers temporaires
L’outil M. Sentiers génère beaucoup de fichiers intermédiaires durant les processus. Ceux-ci sont enregistrés dans un dossier temporaire créé à cet effet par l’outil `Nom du dossier de travaille\Fichier_Temporaire` qui va supprimer automatiquement une grande portion de son contenue à la fin du traitement. Cependant il est pertinent de vider ce fichier après chaque aménagement. De plus, certains fichiers lourds vont s’enregistrer ailleurs dans l’ordinateur. Il est donc important d’aller les vider une fois de temps en temps. Pour cela, il faut supprimer le contenu dans le dossier `AppData\Local\Temp`. La manière la plus simple pour y accéder est d’ouvrir la fenêtre d’explorateur Windows à l’aide du raccourci `Windows+e` et d’écrire dans la barre de recherche `%AppData%`. Normalement, il s’agit d’un dossier caché donc il n’apparaît pas dans l’explorateur. Les étapes pour afficher les dossiers temporaires se trouvent sur ce 
[lien](https://support.microsoft.com/fr-ca/help/14201/windows-show-hidden-files).

Exemples de chemin pour trouver le dossier AppData : 
   * Sous Windows 7: `C:\Users\Utilisateur\AppData\Local\Temp\`
   * Sous Windows 10: `C:\Windows.old\Users\Utilisateur\AppData\Local\Temp\`

# ![](https://i.imgur.com/kEwZA9r.png) Paramètres généraux
![](https://i.imgur.com/x7mS6zT.png)<br>
### MNT<br>
La donnée insérée ici doit être un modèle numérique de terrain (MNT). ESGALE vous suggère d'utiliser un MNT d'une précision d'au minimum un mètre par pixel, pour avoir de meilleurs résultats.
<br> Pour plus d’information sure où trouver les données, cliquez sur ce  [lien](https://github.com/ESGALE/Wiki-Guide/wiki/Les-m%C3%A9thodes#21-pr%C3%A9traitements-li%C3%A9s-au-mnt). <br>

### Couche écoforestière<br>
La donnée insérée ici doit être une la donnée vectorielle de la carte écoforestière du 4e inventaire.<br> Pour plus d’information sure où trouver les données, cliquez sur ce  [lien](https://github.com/ESGALE/Wiki-Guide/wiki/Les-m%C3%A9thodes#22-pr%C3%A9traitements-li%C3%A9s-%C3%A0-la-donn%C3%A9e-%C3%A9coforesti%C3%A8re). <br>

### Zone d'étude<br>
La donnée insérée ici doit être le polygone délimitant la zone d'étude en format vectoriel. Fait important, le polygone ne doit pas comporter de trou "donut hole". <br>
![](https://i.imgur.com/3AoWwd6.png)
> Exemple de "donut hole"

![](https://i.imgur.com/EoEJkzK.png)
> Il faut donc le corriger

### Dossier de travail<br>
Veuillez spécifier le dossier de travail. Ce dossier doit être celui où se situent les données et où les fichiers de sortie vont être sauvegardés tout au long du processus. <br><br>

# ![](https://i.imgur.com/kEwZA9r.png) Génération des couches

## Cours d'eau<br>
Une étape importante est la création de cours d'eau généré à partir du MNT. Cet onglet va permettre à l'utilisateur d'avoir ses cours d'eau permanents et intermittents avec une zone tampon prédéfinie.<br>
![](https://i.imgur.com/Oc14Z9n.png)<br> 
Premièrement, le plugin va générer une matrice de Strahler avec l'outils "strahlerorder" de Saga GIS.

La première étape consiste à lisser les trous et les pics du MNT. Cela permet d'éviter la formation de cuvettes qui peuvent affecter les calculs d’écoulement de l’eau. La fonction « Fill sinks » du plugin SAGA GIS, qui est implémentée dans QGIS, permet de corriger ce problème. 
                    
À partir de ce nouveau MNT, dont les cuvettes et les pics ont été retirés, l’extraction des cours d’eau peut se faire. Le prochain outil à employer est « Strahler Order » de SAGA GIS. Cet outil sert à classifier le réseau hydrographique.
La hiérarchisation de Strahler va attribuer un ordre d’importance à chaque branche du réseau, 1 étant le plus faible, car il n’a pas d’affluent. Lorsque deux branches du même ordre se rejoignent, la valeur de l’ordre est augmentée de 1. Si deux branches d’ordres différents se rejoignent, l’ordre le plus important est conservé.
Il faut ensuite classer les ordres obtenus de façon à pouvoir les employer comme facteur de décision. C’est pourquoi il est nécessaire d’extraire les ordres correspondants aux cours d’eau permanents et intermittents. La classification peut être effectuée en comparant la valeur des ordres obtenus avec des données de référence telles que les cours d’eau de la Base de données topographique du Québec (BDTQ). Dans notre cas de notre zone test, les cours d’eau permanents ont un ordre de 9, 10 et 11, et les cours d’eau intermittents de 7 et 8.
 
On veut limiter le nombre de sentiers qui traversent les cours d’eau et leurs zones inondables. Ainsi, une zone tampon de 10 m s’applique sur les cours d’eau permanents et de 5 m pour les cours d’eau intermittents. Aussi, on doit rajouter une zone tampon de 15 m supplémentaires pour les cours d’eau permanents. Cette dernière zone sera considérée comme favorable pour la potentialité puisqu'il est agréable de marcher près des cours d'eau. La zone tampon de 10 m des cours d'eau permanents sera retirée de la zone tampon de 15 m de façon à ne conserver qu'une bande de 5 m de large à partir de 10 m des cours d'eau permanents. Les distances des zones tampons peuvent toutefois être modulées en fonction des préférences de l'utilisateur.

Le bouton Généer cours d'eau créé trois rasters:
<br>
* [C_Cour_deau_intermittent](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#c_cour_deau_intermittent) <br>
* [C_Cour_deau_permanent](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#c_cour_deau_permanent) <br>
* [P_Bon_Cour_deau_permanent ](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#p_bon_cour_deau_permanent-) <br>

## Pente<br>
L'onglet pente permet à l'utilisateur de générer des matrices de pentes en pourcentage à partir du MNT fourni dans l'onglet paramètres généraux. <br>
![](https://i.imgur.com/hD33uei.png) <br>
**Choisir le nombre de classe de pente** <br> 
Pour débuter, l'utilisateur doit choisir le nombre de classe de pente qu'il désire. Pour cela, un espace (en rouge sur l'image) est disponible pour changer le nombre de classes. Une fois que le nombre de classe est déterminé, il faut remplir le tableau d'une façon précise. <br>

**Remplir le tableau** <br>
Afin que le plugin fonctionne correctement, il faut saisir les entrées dans le tableau d'une façon précise. En premier lieu, il faut écrire les noms que vont porter les matrices de pentes (en bleu sur l'image) dans la colonne "Nom". <br> La colonne "1er intervalle" sert à déterminer les pourcentages de pentes que va constituer cette matrice. Voici les règles à suivre pour écrire l'intervalle.<br>
* Cet intervalle est constitué de deux nombres. 
* Le premier nombre doit être plus petit que le deuxième nombre.
* Le premier nombre doit être suivi d'un trait d'union et du deuxième nombre.
* **Exemple d'écriture à suivre: 10-20**
* Exemples à ne pas suivre: 10 - 20 | 20-10 | 10 20 <br>

La colonne "2ème intervalle" doit respecter les mêmes règles que la colonne "1er intervalle". Elle sert dans le cas où l'utilisateur veut être plus précis dans les limites des pentes pour représenter un type de pente (en vert sur l'image). Lorsque cette colonne n'est pas utilisée, le mot "Valeur" doit être inscrit dans les cases. De plus, il ne doit pas avoir de valeur dans cette colonne si la colonne "1er intervalle" n'est pas utilisée. <br>

**Générer les contraintes liés aux pentes**<br>
Un bouton à cocher est disponible afin de permettre à l'utilisateur de pouvoir générer une matrice de contraintes liée aux pentes. Deux espaces blancs sont disponibles à l'utilisateur pour préciser cette matrice de contraintes. Toutefois, il faut suivre la façon précise pour que le plugin fonctionne. <br> 
* La première case blanche sert à déterminer la valeur maximale tolérée. Donc, si l'utilisateur écrit 60, les pentes supérieures à 60% vont être des contraintes.<br>
* La deuxième case blanche sert à préciser cette matrice. Par exemple, l'utilisateur détermine que des pentes entre 0% et 5% sont contraignantes. Il peut donc écrire dans la deuxième case: 0-5 . Il doit suivre les même règles d'écritures expliquées au point "Remplir le tableau".  <br>

**Bouton [Générer les pentes](https://github.com/ESGALE/Wiki-Guide/wiki/Description-Code-Python-MSentiers#bouton-g%C3%A9n%C3%A9rer-les-pentes)**<br>
Une fois le bouton Générer les pentes est appuyé, le résultat donne des rasters. Le nombre de rasters varie selon le nombre de classes que l'utilisateur a choisi. Voici des exemples de nom de raster pour l'image présentée: <br>
* [P_PenteFavorable](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#p_pentefavorable-) <br>
* [P_PenteSemiFavorable](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#p_pentesemifavorable-) <br>
* [P_PenteNonFavorable](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#p_pentenonfavorable-) <br>

De plus, si l'utilisateur a coché "Générer les contraintes de pente", un raster supplémentaire est créé. Voici le nom du raster : <br>
* [C_slopeContrainte](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#c_slopecontrainte-) <br>


## Autres couches<br>
![](https://i.imgur.com/c0aCwPf.png) <br><br>

## Drainage
Afin de générer une couche de drainage, M. Sentiers utilise la donnée écoforestière, le MNT ainsi que la zone d'étude, tous insérés dans l'onglet "Paramètres généraux". En bref, il vérifie dans la donnée écoforestière le champ "CL_DRAI" et les classent en trois catégories. <br>
* La catégorie "Bon" équivaut aux valeurs "0,1,2". <br>
* La catégorie "Mésique" équivaut aux valeurs "3,4". <br>
* La catégorie "Mauvais" équivaut aux valeurs "5,6". <br>

En se basant sur le guide de la [carte écoforestière](https://www.mffp.gouv.qc.ca/forets/inventaire/pdf/norme-stratification.pdf), vous remarquerez que la classe "CL_DRAI" contient deux chiffres. M. Sentiers tient compte du premier seulement, car le deuxième n'est qu'une spécification supplémentaire. <br><br>
Le bouton **"[Générer les classes de drainage](https://github.com/ESGALE/Wiki-Guide/wiki/Description-Code-Python-MSentiers#bouton-g%C3%A9n%C3%A9rer-les-classes-de-drainage)"** créé trois rasters, soit un pour chaque classe de drainage. <br>
* [P_ClasseDrainageBon](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#p_classedrainagebon-) <br>
* [P_ClasseDrainageMesique](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#p_classedrainagemesique-) <br>
* [P_ClasseDrainageMauvais](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#p_classedrainagemauvais-) <br>

## Écotone
Afin de générer une couche d'écotone, M. Sentiers utilise la donnée écoforestière, le MNT ainsi que la zone d'étude, tous insérés dans l'onglet "Paramètre généraux". En bref, il vérifie dans la donnée écoforestière le champ "GR_ESS". À l'intérieur d'un attribut, ce champ peut contenir plusieurs codes différents. Chaque code est composé de deux lettres. Afin de générer des écotones, soit des changements de type de peuplement, M. Sentiers ne conserve que le premier code du champ, soit le peuplement principal. La largeur de ces écotones peuvent être spécifiée par l'utilisateur. <br>
Le bouton **"[Générer la couche d'écotones](https://github.com/ESGALE/Wiki-Guide/wiki/Description-Code-Python-MSentiers#bouton-g%C3%A9n%C3%A9rer-les-classes-de-drainage)"** crée un raster : <br>
* [P_Ecotone](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#p_ecotone-) <br> 

## Points d'intérêts
Afin de générer une couche de points d'intérêts, M. Sentiers utilise la donnée du comboBox "Fichier vectoriel contenant les points d'intérêts" ainsi que le MNT de l'onglet "Paramètre généraux". En bref, il utilise le SHP fourni par l'utilisateur et crée une zone tampon pour chaque points d'intérêts. Cette zone tampon est variable pour chaque point d'intérêt et se base sur le champ **"Dist"**. Il est donc primordial que le champ **"Dist"** existe dans la table attributaire du SHP. Cette valeur doit être en mètre. Donc, si un point d'intérêt est considéré comme important, il devrait avoir une valeur **Dist** plus élevée que les autres. Ce champ peut être considéré comme le rayonnement qu'un point d'intérêt va avoir. Donc, plus il est intéressant, plus la zone tampon va être grande. Le type du champ doit être en **"Double"**.   <br>
Le bouton **"[Générer les points d'intérêts](https://github.com/ESGALE/Wiki-Guide/wiki/Description-Code-Python-MSentiers#bouton-g%C3%A9n%C3%A9rer-les-points-dint%C3%A9r%C3%AAts)"** crée un raster : <br>
* [P_pts_interet](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#points-dint%C3%A9r%C3%AAts) <br>

## Zone d'exclusion
![](https://i.imgur.com/WAVGfwo.png) <br>

Les zones d’exclusion peuvent être générées de trois façons. La première utilise la carte écoforestière afin de convertir les polygones de l’hydrographie en zone d’exclusion. Cette option est sélectionnée par défaut. La deuxième utilise le même principe que la génération des contraintes liées aux pentes de l’onglet **"[Pente]( https://github.com/ESGALE/Wiki-Guide/wiki/Description-Plugin-M.-Sentiers#pente)"**. La troisième façon permet de mettre en comment plusieurs SHP de polygone des zones à exclure. Plusieurs fonctions peuvent être utilisées à la fois. De plus, tout ce qui n’est pas dans le polygone de la zone d’étude est automatiquement considéré comme exclu.  <br>
Le bouton **"Générer les zones d'exclusion"** crée un raster : <br>
* [E_zone_exlusion](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#zone-dexclusion) <br> 

# ![](https://i.imgur.com/kEwZA9r.png) Pondération

## Choix des critères
![](https://i.imgur.com/agqt2Of.png) <br>

La première étape sert à déterminer le nombre de critère qui va être pondéré avec la méthode d'analyse multicritère AHP. Pour chacun de ces critères, il faut sélectionner tous les rasters des différents critères (P_) et écrire son nom **sans accent**. Une fois que tous les critères ont un nom et un raster, il faut appuyer sur la case "Valider les noms des critères". <br>

## Pondération des critères
![](https://i.imgur.com/8w7DIhW.png) <br>

Cet onglet permet d'appliquer la logique de comparaison par paire que la méthode d'analyse multicritère AHP permet de faire. Pour plus d'informations sur le fonctionnement de AHP [cliquez ici](https://github.com/ESGALE/Wiki-Guide/wiki/AHP-(Analytic-Hierarchy-Process)). <br>

### Le fonctionnement du plugin
Pour compléter la matrice AHP, l'utilisateur doit uniquement écrire des valeurs dans les cases blanches de la matrice. Les valeurs acceptées sont des chiffres entiers entre 1 et 9 ou des fractions entre 1/2 et 1/9. Si des valeurs négatives doivent être inscrites, par exemple le cas de la pente semi favorable face à la pente favorable dans l'exemple, l'utilisateur doit utiliser une fraction, dans ce cas-ci **1/4**. Les symboles et les lettres ne sont pas acceptés par le plugin. <br>

## Poids des contraintes
![](https://i.imgur.com/ZOY6Zoh.png) <br>

Sur cet onglet, l'utilisateur a la possibilité d'ajouter des rasters afin de les unir en un seul raster. Pour cela, l'utilisateur doit déterminer le nombre de contraintes qu'il possède. Dans la première colonne, il doit écrire un poids qui va être attribué au raster correspondant. Habituellement, les valeurs se retrouvent dans un intervalle entre 500 et 1250. <br>
Pour plus d'informations sur le poids des contraintes [cliquez ici](https://github.com/ESGALE/Wiki-Guide/wiki/Les-m%C3%A9thodes#32-pond%C3%A9ration-des-contraintes). <br>
Le bouton **"Générer les contraintes"** crée un raster : <br>
* [C_contrainteFin](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#poids-contraintes) <br> 

## Matrice de potentialité
![](https://i.imgur.com/SXlwg0w.png) <br>


Les critères entrés dans l'onglet "Choix des critères" sont affichés avec leurs valeurs correspondantes. Une couleur de fond est affichée en fonction du résultat. Si les cases sont vertes, cela signifie que le CR (Ratio de cohérence) est inférieur à 10% (0,10), soit la valeur seuil de la méthode AHP. Si les cases sont rouges, cela signifie que la pondération des critères ne suit pas un ordre logique. L'utilisateur doit donc changer la pondération des critères dans l'onglet "Pondération des critères".<br>
Une fois que le CR est inférieur à 10%, l'utilisateur peut ajouter un raster de **zone d'exclusion**. Cette couche sert de masque sur la matrice de potentialité où les pixels vont avoir des valeurs null. De plus, l'utilisateur peut ajouter un raster de **zone de contrainte**. Ce raster est créé dans l'onglet "Poids des contraintes". 
<br>
Le bouton **"Attribuer les poids aux critères"** crée un raster : <br>
* [MatricePotentialiteFin](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#matrice-potentialit%C3%A9) <br> 

# ![](https://i.imgur.com/kEwZA9r.png) Génération des corridors <br>
## Création des corridors
Nous entrons maintenant dans la dernière grosse partie du plugin. Il s'agît de générer les corridors et de les hiérarchiser. Pour les générer, il faut les données suivantes: 
* La matrice de potentialité générée à l'étape précédente
* Un point de départ en format vectoriel
* Un point d'arrivée en format vectoriel
   
![](https://i.imgur.com/cIblgcs.png)

Il faut choisir le point de départ à **Point de départ** et le point d'arrivée à **Point d'arrivée**. Ensuite, il faut choisir le nombre de corridors que l'on souhaite créer. Finalement, il reste à choisir la largeur désirée pour les corridors en mètres. **Attention**, il s'agît ici d'une largeur de corridor, et non d'un rayon.

Il ne reste plus qu'à appuyer sur le bouton [**Générer les corridors**](https://github.com/ESGALE/Wiki-Guide/wiki/Description-Code-Python-MSentiers#bouton-g%C3%A9n%C3%A9rer-les-corridors) qui va créer la couche vectorielle suivante:
* [[nom du Point de départ]vers[nom du Point d'arrivée]I[nombre d'itération]L[largeur des corridors].shp](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#cr%C3%A9ation-des-corridors)

## Hiérarchisation des corridors
La dernière étape consiste à hiérarchiser les corridors créés. La méthode de hiérarchisation retenue est d'utiliser les critères faisant partie de l'intérêt du marcheur. La première étape est de choisir la couche vectorielle contenant les corridors. Ensuite, il faut choisir le nombre de critères utilisés pour caractériser l'intérêt du marcheur et indiquer quelles couches contiennent les informations sur ces couches.
> NB La couche vectorielle contenant les corridors doit être dans le dossier de travail défini dans les paramètres généraux. Cela ne devrait pas poser de problème car ils sont automatiquement générés dans le bon dossier. Cela peut devenir problématique lorsque l'utilisateur déplace le fichier entre le moment où les corridors sont générés et le moment où il les hiérarchise.

![](https://i.imgur.com/Odoby3v.png)

Dans l'exemple, il y avait trois critères reliés à l'intérêt du marcheur:
* Les écotones
* Les points d'intérêts
* La proximité de cours d'eau permanent

Il ne reste plus qu'à appuyer sur le bouton [**Hiérarchiser les corridors**](https://github.com/ESGALE/Wiki-Guide/wiki/Description-Code-Python-MSentiers#-onglet-hi%C3%A9rarchisation-des-corridors). Il n'y a pas de nouvelle couche générée à cette étape. Il s'agit simplement d'une mise à jour de la couche "corridorMerge.shp". Par contre, il va y avoir un nouveau champ intitulé [**"Score_sum"**](https://github.com/ESGALE/Wiki-Guide/wiki/Les-r%C3%A9sultats-attendus#score_sum). Plus la valeur de ce champ est élevée, plus le corridor sera considéré comme étant "meilleur".