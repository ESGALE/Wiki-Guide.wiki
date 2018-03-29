Sur cette page, l'ensemble des étapes à suivre seront détailé afin de créer les matrices des pentes pour finalement les inclures dans la matrice de potentialité. Le but de cette étape est de classifier les types de drainages (nul, faible, élevé...) afin de pouvoir mettre un poids sur ces classes. Le poids a été déterminé à l'étape précédente avec la méthode AHP.

1. Intégration de la donnée écorforestières dans un SIG. <br>
* Tout d'abord, dans un SIG, il faut intégrer la donnée écoforestière, soit la carte écoforestière 4e inventaire. <br><br>
`La valeur “CL_DRAI” correspond au drainage.` <br>

2. Attribuer la valeur des codes CL_DRAI dans un nouveau champ de drainage. Le but de cette étape servira à faciliter la technique pour créer des rasters pour chaque classes de drainage. Ici, nous allons simuler qu'on désire avoir 4 classe de drainages.

* Tout d'abord, créer un nouveau champ **Drain** dans la table attributaire (nombre entier).<br><br>
![](https://image.ibb.co/cLxcFS/New_Champ_Drain.png)
> Création d'un nouveau champ

* Par la suite, il faut mettre dans le champ **Drain** les valeurs suivantes afin de créer les 4 classes:<br><br>
`Les codes CL_DRAI 0-1-2 signifie un bon drainage --> 1`    
`Les codes CL_DRAI 3-4 signifie un drainage correcte --> 2`    
`Les codes CL_DRAI 5-6 signifie un drainage mauvais --> 3`    
`Le code CO_TER **"EAU"** signifie de la présence d’eau --> 9`   
* Prendre note que la valeur 9 est considérée comme étant interdite, car il s'agit d'un lac<br><br>
![](https://image.ibb.co/hu2SFS/Champ_Drain_Vs_Cl_Drain.png)
> Exemple de résultat suite à la manipulation

3. Faire une donnée matricielle avec la donnée vectorielle (Polygon to Raster) <br>
* Pour ce faire, il faut utiliser l'outil "Rastériser" <br><br>
![](https://image.ibb.co/kBdsFS/Rasteriser.png) <br>
* Dans l'outil, il faut le rastériser avec le champ **Drain**. <br><br>
 `Donne le RasterDrainage` <br>
> **---------------------Intégrer l'image de Dominic-----------------------------**

4. Création des rasters pour chacun des types de drainage
* Ouvrir l'outil **Raster Calculator**
* Pour les valeurs interdites <br>
`RasterDrainage => 9 Donne DrainageInterdit`
* Pour les valeurs de drainage bon<br>
 `RasterDrainage = 1 Donne DrainageBon`
* Pour les valeurs de drainage mésique<br>
 `RasterDrainage = 2 Donne DrainageMesique`
* Pour les valeurs de drainage mauvais<br>
 `RasterDrainage = 3 Donne DrainageMauvais`   

5. Il ne reste plus qu'à attribuer la valeur AHP aux différents raster crées à partir de l'étape 3. Pour ce faire:
* Ouvrir l'outil **Raster Calculator**
* Pour le raster DrainageBon<br>
 `DrainageBon * ValeurAHP`   
* Pour le raster DrainageMesique<br>
 `DrainageMesique * ValeurAHP`   
* Pour le raster DrainageMauvais<br>
 `DrainageMauvais * ValeurAHP`   
* Pour le raster DrainageInterdit<br>
 `DrainageInterdit* ValeurAHP`<br><br>

**Voilà, vous avez maintenant créé un nouveau champ de drainage à partir de la donnée écoforestière, créé des classes de drainage selon vos critères et vous leurs avez attributé la pondération AHP!**