Sur cette page, l'ensemble des étapes à suivre seront détaillé afin de créer les matrices des pentes pour finalement les inclure dans la matrice de potentialité. Le but de cette étape est de classifier les types de pentes (nul, faible, élevé...) afin de pouvoir mettre un poids sur ces classes. Le poids a été déterminé à l'étape précédente avec la méthode AHP. 

1. Tout d'abord, il faut importer le MNT dans le SIG QGis.<br><br>
`Importer le MNT dans Qgis`   
     
2. La prochaine étape consiste à calculer les pentes en pourcentage. Pour ce faire il faut utiliser l'outil "R.Slope.Aspect".<br><br>
`Dans la fenêtre de boite à outils à droite, écrire "R.Slope.Aspect"`   
`Cocher seulement le traitement Slope`<br><br>
Le résultat est un raster qui affiche une valeur de pente en pourcentage pour chaque pixel.   

3. Afin de créer des raster pour différente classe de pente, il faut utiliser l'outil "RasterCalculator" de QGis. Ici nous allons créer des classes fictives de pentes. Supposons que nous désirons créer trois classes. La première serait la classe à faible potentiel, soit entre 0 et 3% ainsi qu'entre 41 et 60%. La deuxième classe représenterait la classe à fort potentiel, soit entre 4% et 40%. La dernière classe serait les zones où les pentes sont très élevé, par conséquent il faudrait les éviter le plus possible.<br><br>
Tout d'abord, il faut ouvrir l'outil "RasterCalculator"<br><br>  
**Étape pour la classe 1**    
Il faut écrire ce code afin de créer le raster des pentes entre 0 et 3% : `"Slope" <= 3`   où "Slope" est votre raster de pente créé à la deuxième étape.   
Cela crée votre raster "Slope3"   
Afin de créer le raster entre 41 et 60%, il faut écrire ce code: `"Slope" > 40 AND "Slope" <= 60`    
Cela crée votre raster "Slope40_60"<br><br>
**Étape pour les classes 2 et 3**   
Faire la même logique que pour la classe 1 afin d'avoir en votre possession les différents raster.   

4. Bla bla bla
