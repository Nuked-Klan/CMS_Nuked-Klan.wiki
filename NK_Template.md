### nkTemplate_init($module = null)

Initialise les fichiers Javascript et les feuilles de styles par défaut.

Initialise les classes Css issue des globales de la couleur du thème (**$bgcolor**)

Elle possède un paramètre, **$module**, qui est le nom du module dont les fichiers Javascript et la feuille de style doivent être inclus.

Les feuilles de style sont inclus dans un ordre bien précis afin de permettre la surcharge des propriétés css :

**Plugins** -> **Défaut** -> **Module** -> **Templates**


***

### nkTemplate_setBgColors()
Initialise les classes Css issue des 4 globales de la couleur du thème (**$bgcolor**)

Les valeurs par défaut au cas ou les globales serait manquantes sont : 

**bgcolor1** => **#666**

**bgcolor2** => **#777**

**bgcolor3** => **#444**

**bgcolor4** => **#999**


