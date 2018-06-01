# Création des corridors
Nous entrons maintenant dans la dernière grosse partie du plugin. Il s'agît de générer les corridors et de les hiérarchiser. Pour les générer, il faut les données suivantes: 
* La matrice de potentialité générée à l'étape précédente
* Un point de départ en format vectoriel
* Un point d'arrivée en format vectoriel
   
![](https://i.imgur.com/cIblgcs.png)

Il faut choisir le point de départ au **Point A** et le point d'arrivée au **Point B**. Ensuite, il faut choisir le nombre de corridors que l'on souhaite créer. Finalement, il reste à choisir la largeur désirée pour les corridors en mètres. **Attention**, il s'agît ici d'une largeur de corridor, et non d'un rayon.

Il ne reste plus qu'à appuyer sur le bouton "Générer les corridors".

# Hiérarchisation des corridors
La dernière étape consiste à hiérarchiser les corridors créés. La méthode de hiérarchisation retenue est d'utiliser les critères faisant partie de l'intérêt du marcheur. La première étape est de choisir la couche vectorielle contenant les corridors. Ensuite, il faut choisir le nombre de critères utilisés pour caractériser l'intérêt du marcheur et indiquer quelles couches contiennent les informations sur ces couches.

![](https://i.imgur.com/uwBzzt3.png)

Dans l'exemple, il y avait trois critères reliés à l'intérêt du marcheur:
* Les écotones
* Les points d'intérêts
* La proximité de cours d'eau permantent

Il ne reste plus qu'à appuyer sur le bouton "Hiérarchiser les corridors". Dans la couche générée, il va y avoir un nouveau champ intitulé "Score". Plus la valeur de ce champ est élevée, plus le corridor sera considéré comme étant "meilleur".