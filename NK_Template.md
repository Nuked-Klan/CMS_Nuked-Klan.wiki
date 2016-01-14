### nkTemplate_init($module)

**Paramètres** :

string _$module_ : Le nom du module courant.


**Valeur de retour** : Aucune

> Initialise les données par défaut de la librairie nkTemplate.

> Si _$module_ n'est pas défini (_null_), il n'y a pas aucun design de page (_none_).

> Sinon, par défaut, le design de page complet est utilisé (_fullPage_)

> Par défaut, l'interface défini est _frontend_, sauf si le module est _Admin_ ou si la page est _admin_, _backend_ est utilisé.

> Si l'interface défini est _backend_, la fonction _nkTemplate_adminInit_ est executé.

***

### nkTemplate_moduleInit($module)

Initialise les fichiers Javascript et les feuilles de styles par défaut pour le frontend du module.

Le paramètre **$module** est le nom du module dont les fichiers Javascript et la feuille de style doivent être inclus.

Les feuilles de style sont inclus dans un ordre bien précis afin de permettre la surcharge des propriétés css :

**Plugins** -> **Défaut** -> **Module** -> **Templates**

***

### nkTemplate_adminInit($module)

Initialise les fichiers Javascript et les feuilles de styles par défaut pour le backend du module.

Le paramètre **$module** est le nom du module dont les fichiers Javascript et la feuille de style doivent être inclus.

Les feuilles de style sont inclus dans un ordre bien précis afin de permettre la surcharge des propriétés css :

**Templates** -> **Plugins** -> **Module**

***

### nkTemplate_setBgColors()

Charge le fichier des couleurs du thème et ajoute a la(aux) couleur(s) manquante une valeur par défaut. 

**bgcolor1** => **#666**

**bgcolor2** => **#777**

**bgcolor3** => **#444**

**bgcolor4** => **#999**



***

### nkTemplate_loadModuleMedias()


***

### nkTemplate_setTitle($title, $add = false)


***

### nkTemplate_getInterface()


***

### nkTemplate_setPageDesign($pageDesign)


***

### nkTemplate_getPageDesign()


***

### nkTemplate_getTopOfPage()


***

### nkTemplate_getFooterOfPage()


***

### applyTemplate($path, $data = array())


***

### nkTemplate_addCSSFile($file, $media = 'screen', $conditionalComment = false)


***

### nkTemplate_addCSS($style)


***

### nkTemplate_getCSS()


***

### nkTemplate_addJSFile($file, $type = 'normal')


***

### nkTemplate_addJS($script, $jsType = 'normal')


***

### nkTemplate_getJSFiles($fileType)


***

### nkTemplate_getJS()


***

### nkTemplate_append($contentTop)


***

### nkTemplate_renderPage($content)

***

### get_blok($side)











------------------------------------------------------------------------------------------
## nkTemplate_init($module = null)

Initialise les fichiers Javascript et les feuilles de styles par défaut.

Initialise les classes Css issue des globales de la couleur du thème (**$bgcolor**)

Elle possède un paramètre, **$module**, qui est le nom du module dont les fichiers Javascript et la feuille de style doivent être inclus.

Les feuilles de style sont inclus dans un ordre bien précis afin de permettre la surcharge des propriétés css :

**Plugins** -> **Défaut** -> **Module** -> **Templates**

***

## nkTemplate_setBgColors()
Initialise les classes Css issue des 4 globales de la couleur du thème (**$bgcolor**)

La classe css correspondant à la propriété **background** de la globale **$bgcolor** se nomme **nkBgColor**

La classe css correspondant à la propriété **border-color** de la globale **$bgcolor** se nomme **nkBorderColor** (Note : !important est utilisé pour cette déclaration Css)