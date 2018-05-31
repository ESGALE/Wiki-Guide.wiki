# Cours d'eau<br>

# Pente<br>
L'onglet pente permet à l'utilisateur de générer des matrices de pentes en pourcentage à partir du MNT fourni dans l'onglet paramètre généraux. <br>
![](https://i.imgur.com/hD33uei.png)
### Choisir le nombre de classe de pente <br> 
Pour débuter, l'utilisateur doit choisir le nombre de classe de pente qu'il désire. Pour ce faire, un espace (en rouge sur l'image) est disponible pour changer le nombre de classe. Une fois que le nombre de classe est déterminé, il faut remplir le tableau d'une façon précise. <br>
### Remplir le tableau <br>
Afin que le plugin fonctionne correctement, il faut saisir les entrées dans le tableau d'une façon précise. En premier lieu, il faut écrire les noms que vont porter les matrices de pentes (en bleu sur l'image) dans la colonne "Nom". <br> La colonne "1ère intervalle" sert à déterminer les pourcentages de pentes que va constituer cette matrice. Voici les règles à suivre pour écrire l'intervalle.<br>
* Cette intervalle est constitué de deux nombres. 
* Le premier nombre doit être plus petit que le deuxième nombre
* Le premier nombre doit être suivi d'un trait d'union et du deuxième nombre.
* **Exemple d'écriture à suivre: 10-20**
* Exemples à ne pas suivre: 10 - 20 | 20-10 | 10 20 <br>

La colonne "2ème intervalle" doit respecter les mêmes règles que la colonne "1ère intervalle". Elle sert dans le cas où l'utilisateur veut être plus précis dans les limites des pentes pour représenter un type de pente (en vert sur l'image). Lorsque cette colonne n'est pas utilisé, le mot "Valeur" doit être inscrit dans les cases. De plus, il ne doit pas avoir de valeur dans cette colonne si la colonne "1ère intervalle" n'est pas utilisée. <br>
### Générer les contraintes liés aux pentes
Un bouton à cocher est disponible afin de permettre à l'utilisateur de pouvoir générer un matrice de contrainte lié aux pentes. Deux espaces blanches sont disponibles à l'utilisateur pour préciser cette matrice de contrainte. Toute fois, il faut suivre la façon précise pour que le plugin fonctionne. <br> 
* La première case blanche sert à déterminer la valeur maximale toléré. Donc, si l'utilisateur écrit 60, les pentes en haut de 60% vont être des contraintes.<br>
* La deuxième case blanche sert à préciser cette matrice. Par exemple, l'utilisateur détermine que des pentes entre 0% et 5% sont contraignantes. Il peut donc écrire dans la deuxième case: 0-5 . Il doit suivre les même règles d'écritures expliqué au point "Remplir le tableau".  


# Autres couches<br>

# Zone d'exclusion

***

## Fonctionnement des boutons du plugin pour l'onglet "Génération des couches"

### Bouton "Valider les noms des critères"
**def "slopeBut" dans le script Python** <br>
La fonction fait X choses. <br>

1. Le plugin crée des pentes en pourcentage. <br> 
   1.1 Il utilise le MNT qui a été fourni par l'utilisateur dans l'onglet "Paramètres généraux" ainsi que le shp de la zone d'étude. <br>
   1.2 