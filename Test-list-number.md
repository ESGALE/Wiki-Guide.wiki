<!DOCTYPE html>
<html>
<body>
<p>
Sur cette page, l'ensemble des étapes à suivre seront détaillé afin de créer les matrices des pentes pour finalement les inclure dans la matrice de potentialité. Le but de cette étape est de classifier les types de pentes (nul, faible, élevé...) afin de pouvoir mettre un poids sur ces classes. Le poids a été déterminé à l'étape précédente avec la méthode AHP.
</p>

<ol>
  <li>Tout d'abord, il faut importer le MNT dans le SIG QGis.</li><br>
  <ul>
  <li>Importer le MNT dans Qgis</li><br>
  </ul>
  <li>La prochaine étape consiste à calculer les pentes en pourcentage. Pour ce faire il faut utiliser l'outil <q>R.Slope.Aspect.</q></li>
  <blockquote>Dans la fenêtre de boite à outils à droite, écrire <q>R.Slope.Aspect</q><br>
  Cocher seulement le traitement Slope</blockquote><br>
  <p>Le résultat est un raster qui affiche une valeur de pente en pourcentage pour chaque pixel.</p>
  <li>Afin de créer des raster pour différente classe de pente, il faut utiliser l'outil "RasterCalculator" de QGis. Ici nous allons créer des classes fictives de pentes. Supposons que nous désirons créer trois classes. La première serait la classe à faible potentiel, soit entre 0 et 3% ainsi qu'entre 41 et 60%. La deuxième classe représenterait la classe à fort potentiel, soit entre 4% et 40%. La dernière classe serait les zones où les pentes sont très élevé, par conséquent il faudrait les éviter le plus possible</li><br>
  <blockquote>Tout d'abord, il faut ouvrir l'outil <q>RasterCalculator</q><br><h4>Étape pour la classe 1</h4>
  <ul>
  <li>Il faut écrire ce code afin de créer le raster des pentes entre 0 et 3% :<b>( "Slope" &le; 3 )</b>où "Slope" est votre raster de pente créé à la deuxième étape.</li> <br>
  <li>Cela crée votre raster "Slope3"</li><br>
  <li>Afin de créer le raster entre 41 et 60%, il faut écrire ce code:<b>( "Slope" &gt; 40 AND "Slope" &le; 60 )</b></li><br>
  <li>Cela crée votre raster "Slope40_60"</li><br>
  </ul>
  <b>Étape pour les classes 2 et 3</b>
  <ul>
  <li>Faire la même logique que pour la classe 1 afin d'avoir en votre possession les différents raster.</li><br>
  </ul>
  </blockquote>
</ol> 

</body>
</html>
