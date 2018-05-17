# 1. Intégrer les points d'intérêts
Dans un premier temps, il faut importer deux points d'intérêts dans le logiciel dans le but de tracer des corridors potentiels entre ceux-ci. Les points doivent être sur des fichiers de forme séparé (shp).

# 2. Créer la matrice de coûts cumulatifs
Dans un deuxième temps, il faut concevoir la matrice de coûts cumulatifs. Cette matrice sert à calculer pour chaque pixel, le coût de déplacement minimal pour s'y rendre à partir d'un point de départ, dans notre cas, un point d'intérêt. Cette matrice va servir dans l'élaboration du chemin de moindre coûts. Pour cela, il faut utiliser l'algorithme **r.cost.points** issus de Grass GIS. Cet algorithme peut être trouvé en allant dans la boîte 

[Insérer l'image de la fenêtre de coût cumulatif]

