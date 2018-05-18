### Attention!
La méthode manuelle n'est pas à recommander puisque la méthode automatique via le plugin fonctionne bien. Pour des raisons hors de notre contrôle, l'algorithme **Least cost paths** ne fonctionne pas convenablement sur QGIS 2.18.12. Par contre, l'algorithme fonctionne bien sur 2.16.0...

# 4.1. Intégrer les points d'intérêts
Dans un premier temps, il faut importer deux points d'intérêts dans le logiciel dans le but de tracer des corridors potentiels entre ceux-ci. Les points doivent être sur des fichiers shapefiles séparés, donc un point par shapefile.

# 4.2. Créer la matrice de coût cumulatif
Dans un deuxième temps, il faut concevoir la matrice de coût cumulatif. Cette matrice sert à calculer pour chaque pixel, le coût de déplacement minimal pour s'y rendre à partir d'un point de départ, dans notre cas, un point d'intérêt. Cette matrice va servir dans l'élaboration du chemin de moindre coût. Pour cela, il faut utiliser l'algorithme **r.cost.points** issu de Grass GIS*.

> *Cet algorithme peut être trouvé en allant dans la boîte à outils. Celle-ci se retrouve sous l'onglet **Traitement**. Il est possible que la boîte à outils ne s'y retrouve pas. Dans ce cas, il faut aller sous l'onglet **Extension** -> **Installer/gérer les extensions** et installer l'extension **Processing**. Suite à cela, la boîte à outils devraient se retrouver sous l'onglet **Traitement**.

[Insérer l'image de la fenêtre de coût cumulatif]

* La première boîte, **Unit cost layer**, doit contenir la matrice de potentialité obtenue suite à l'étape générale 3.   
* La deuxième boîte, **Start points**, doit contenir le fichier de forme avec le point d'intérêt de départ.   
* La troisième boîte, **Stop points**, doit contenir le fichier de forme avec le point d'intérêt d'arrivée.   
* Finalement, la boîte **Cumulative cost** doit contenir le chemin ainsi que le nom du fichier désiré en sortie.   

Les autres options n'ont pas besoin d'être modifiées pour que le processus fonctionne convenablement. 

[insérer l'image du résultat du coût cumulatif]

# 4.3 Créer le chemin de moindre coûts
Dans un troisième temps, il faut calculer le chemin de moindre coût à partir de l'algorithme **Least cost paths** issu de **Saga GIS**. L'algorithme peut se trouver en allant dans la barre de recherche de la boîte à outils. Sa fonction est de calculer le chemin le moins coûteux avec la matrice de coût cumulatif entre les points de départ et d'arrivée.

[Insérer l'image de la fenêtre de Least cost paths]

* La première boîte, **Source Point(s)**, doit contenir **uniquement le deuxième point**, soit le point d'arrivée. La raison est que la matrice du coût cumulatif commence à partir du point de départ, donc laisser le point de départ présent à l'étape du chemin de moindre coût ferait en sorte que l'algorithme choisirait le point de départ comme point d'arrivée puisque c'est le moins coûteux.
* La deuxième boîte, **Accumulated cost**, doit contenir la matrice de coût cumulatif.
* La dernière boîte, **Profile (lines)**, doit contenir le chemin et le nom du fichier de sortie désiré.

[Insérer l'image du chemin de moindre coût]

# 4.4 Itérer le processus
La méthode actuelle manque un élément important pour qu'elle soit efficace. Elle ne crée qu'un chemin, soit celui le moins coûteux. Pour régler le problème, il faut créer un processus itératif qui va ajouter un coût de déplacement supplémentaire sur la matrice de potentialité après qu'un chemin de moindre coût soit généré. Par la suite, il suffit de répéter les étapes précédentes pour obtenir un nouveau chemin de moindre coût qui considère la nouvelle matrice de potentialité.
## 4.4.1 Créer une zone tampon
Premièrement, il faut créer une zone tampon sur le chemin de moindre coût obtenu précédemment. Celle-ci sert à donner une largeur définie au chemin qui a été créé. De cette manière, Pour exécuter cette commande, utilisez l'algorithme **Distance tampon fixe**, de QGIS, retrouvé sous l'onglet **Vecteur** -> **Outils de géotraitement**.

[Insérer l'image de la fenêtre de buffer]

* La première boîte, **Couche en entrée**, doit contenir la couche vectorielle du chemin de moindre coût obtenu suite à l'étape 4.3.
* La deuxième boîte, **Distance**, doit contenir le rayon de la zone tampon désirée (en m). En d'autres mots, si l'utilisateur mets une valeur de "5" m, l'algorithme va créer une zone tampon sur le chemin d'une largeur totale de 10 m, soit 5 m de chaque côté. Une valeur de 5 m de rayon (donc largeur totale de 10 m) permet d'avoir une variation satisfaisante pour les chemins créés.
* La troisième boîte, **Segments**, sert à définir la précision des contours de la zone tampon. Plus le nombre est élevé, plus le polygone généré sera précis. La valeur par défaut de "5" est amplement convenable pour le but de l'exercice.
* La quatrième boîte, **Dissoudre le résultat**, sert à fusionner les différentes entités dans une même couche en une seule entité. Cette option n'est pas nécessaire pour l'utilisation que l'on fait de l'algorithme car il n'y a qu'une seule entité dans la couche de toute manière. Vous pouvez donc laisser la boîte décochée.
* La cinquième boîte, **Tampon**, doit contenir le chemin et le nom du fichier de sortie désiré.

[Insérer l'image du résultat du buffer]

## 4.4.2 Ajout d'une nouvelle entité
À ce point, il faut créer une nouvelle entité qui va avoir une couverture similaire à la matrice de potentialité. Par contre, la nouvelle entité ne doit pas couvrir la zone tampon. Cette étape est importante car elle permet de conserver la bonne couverture lors des étapes postérieures. Le résultat devrait ressembler à cela:

[Insérer l'image de la couverture buffer]

## 4.4.3 Ajout d'un nouveau champ "Poids"
Il faut à présent ajouter un nouveau champ dans la couche de la zone tampon. Pour cela, il faut aller dans la table d'attributs pour accéder au bouton d'ajout de champ.

[Insérer l'image de l'ajout d'un champ]

Le nouveau champ doit être de type **Nombre décimal (double)** pour être sûr qu'il n'y aura pas de problème avec le format.    
Dans le cadre de l'exercice, la valeur ajoutée suite à chaque itération est de 10%. Pour cela, la valeur "0.1" doit être mise dans le nouveau champ pour l'entité contenant la zone tampon du chemin de moindre coût. Il faut mettre une valeur de "0" pour l'entité qui sert à conserver la couverture de la matrice de potentialité.

[Insérer l'image de la valeur des champs]

## 4.4.4 Rasteriser la couche
Dans le but d'ajouter un poids sur la matrice de potentialité, il faut convertir la couche en raster. Pour cela, il faut utiliser l'algorithme **Rastériser (vecteur vers raster)** dans l'onglet **Raster** -> **Conversion**.

[Insérer l'image de rastériser]

* La première boîte, **Fichier source (shapefile)**, doit contenir la couche que l'on souhaite rastériser, soit la couche tampon dans le cas échéant.
* La deuxième boîte, **Champ d'attribut**, doit contenir le nom du champ dans lequel les poids (0 et 0.1) se retrouvent.
* La troisième boîte, ** Fichier de sortie pour les vecteurs rastérisés**, doit contenir le chemin et le nom du fichier de sortie désiré. Si le nom du fichier de sortie n'existe pas encore, une fenêtre d'avertissement va apparaître indiquant que le fichier a été créé.
* Les autres paramètres peuvent rester par défaut.

Le résultat devrait ressembler à cela:

[Insérer l'image rasterize output]

## 4.4.5 Ajuster la valeur du raster
L'étape suivante consiste à prendre le raster créé et de faire une addition de "1" sur l'ensemble des pixels. Pour l'instant, les pixels du raster ont des valeurs de 0 ou de 0,1. L'objectif est d'avoir des valeurs de "1" pour les pixels inchangés et des valeurs de "0.1" pour les pixels où le corridor est passé. Il faut procéder de cette manière car sinon les valeurs à l'extérieur des polygones vont être de "0", faisant un raster avec des valeurs de 0, 1 et 1,1. Il faut utiliser la **Calculatrice raster**, qui se trouve sous l'onglet **Raster** pour faire cette manipulation.

[Insérer l'image de tampon sum]

Dans la partie de droite, il faut choisir le chemin, le nom du fichier ainsi que le format de sortie. Le format désiré est le **GeoTIFF**. Il est important de s'assurer d'avoir la bonne emprise, en appuyant sur le bouton **Emprise actuelle de la couche**. Il est également important de s'assurer que toutes les couches soient dans la même projection, c'est-à-dire le SCR dans la fenêtre de commande.

Ensuite, il faut écrire l'équation suivante dans l'espace désigné à cet effet dans le bas de la fenêtre:
`"Tampon@1" + 1`

## 4.4.6 Ajouter le poids sur la matrice de pontentialité
Il ne reste qu'une étape pour avoir une nouvelle matrice de potentialité. Il s'agit de multiplier la matrice créée à l'étape 4.4.5 avec la matrice de potentialité dans la **Calculatrice raster**.

[Insérer l'image de la fenêtre pour matpot iter 1]

Dans cette fenêtre il faut faire les mêmes étapes qu'à l'étape 4.4.5 mais l'équation est différente. Celle-ci devrait ressembler à cela:   
`"MatriceDePotentialite@1" x "TamponSum1@1"`

La nouvelle matrice de potentialité a maintenant un poids supplémentaire de 10% pour un corridor de 10 mètres de large sur le chemin de moindre coût.

[Insérer l'image du résultat de matpotiter1]

On peut voir les légères variations aux endroits où le corridor passait.

## 4.4.7 Répéter le processus jusqu'à satisfaction
Maintenant qu'une nouvelle matrice de potentialité est générée, il suffit de répéter les étapes 4.2 à 4.4 jusqu'à avoir un nombre de corridors désirés.


