Sur cette page, l'ensemble des étapes à suivre seront détailé afin de créer les matrices des pentes pour finalement les inclures dans la matrice de potentialité. Le but de cette étape est de classifier les types de drainages (nul, faible, élevé...) afin de pouvoir mettre un poids sur ces classes. Le poids a été déterminé à l'étape précédente avec la méthode AHP.

1. Intégration de la donnée écorforestières dans un SIG. <br>
* Tout d'abord, dans un SIG, il faut intégrer la donnée écoforestière, soit la carte écoforestière 4e inventaire. <br><br>
`Selon la carte écoforestière, la valeur “CL_DRAI” correspond au drainage.` <br>

2. Ajuster les classes de drainage    
* Créer un nouveau champs **Drain** dans la table attributaire (nombre entier).   
* Mettre dans le champs **Drain** les valeurs suivantes:<br><br>
`Les codes 0-1-2 signifie un bon drainage = 1`    
`Les codes 3-4 signifie un drainage correcte = 2`    
`Les codes 5-6 signifie un drainage mauvais = 3`    
`Le code 9 signifie de la présence d’eau = p`   

3. Faire une donnée matricielle avec la donnée vectorielle   
* Polygon vers raster avec le nouveau champs Drain (Threshold de 3000) donne le RasterForet
4. Raster Calculator
* Pour les valeurs à enlever `RasterForet => 9 Donne DrainageEnlever`
* Pour les valeurs de drainage bon `RasterForet = 1 Donne DrainageBon`
* Pour les valeurs de drainage mésique `RasterForet = 2 Donne DrainageMesique`
* Pour les valeurs de drainage mauvais `RasterForet = 3 Donne DrainageMauvais`   
5. Mettre la valeur des Raster résultants avec la valeur que AHP donne
* Pour le raster RF1 `RF1 * ValeurAHP`   
* Pour le raster RF2 `RF2 * ValeurAHP`   
* Pour le raster RF3 `RF3 * ValeurAHP`   
* Pour le raster RF9 `RF9 * ValeurAHP`    
