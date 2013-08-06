## 1. Environnement
### 1.1. Editeur
### 1.2. Plugin EditorConfig
### 1.3. Configuration WAMP/LAMP/MAMP
## 2. General
### 2.1. Fichiers
* Les fichiers PHP doivent être nommés en respectant la norme **lowerCamelCase**.
* Les fichiers relatifs au core du CMS doivent être préfixé de mot "nk".

**Exception :**
Les fichiers JS et CSS des modules doivent **OBLIGATOIREMENT** avoir le nom du module dans lequel ils se trouvent.
> Exemple : Dans le module Forum, les fichiers seront Forum.js et Forum.css

* Tous les fichiers PHP doivent commencer par la balise ouvrante de php :
`<?php`

* Tous les fichiers doivent se terminer par une ligne vierge

* Tous les nouveaux fichiers ou les fichiers recodés "façon" 1.8 doivent contenir cette entête :
```php
<?php
/**
 * {Nom du fichier}
 *
 * {Description}
 *
 * @version 1.8
 * @link http://www.nuked-klan.org Clan Management System for Gamers
 * @license http://opensource.org/licenses/gpl-license.php GNU Public License
 * @copyright 2001-2013 Nuked-Klan (Registred Trademark)
 */

defined('INDEX_CHECK') or die ("You can't run this file alone.");
```
NB. : Une page 404 devra remplacer ce message d'erreur peu esthétique.

### 2.2. Encodage
Tous les fichiers du CMS doivent être enregistré en **Latin1 (ISO 8859-1)**

### 2.3. Lignes
* Les fins de lignes doivent être de type UNIX (LF)
* Les lignes vides ne doivent pas contenir d'espaces ou de tabulations
* Les lignes trop longues doivent être coupées en plusieurs segments
```php
<?php
// Mauvaise pratique
if ($nuked['nk_status'] == 'closed' && (nkHasVisitor() || !nkAccessAdmin('Admin')) && $_REQUEST['op'] != 'login_screen' && $_REQUEST['op'] != 'login_message' && $_REQUEST['op'] != 'login') {
    // code ...
}
// Bonne pratique
if ($nuked['nk_status'] == 'closed'
    && (nkHasVisitor() || !nkAccessAdmin('Admin'))
    && $_REQUEST['op'] != 'login_screen'
    && $_REQUEST['op'] != 'login_message'
    && $_REQUEST['op'] != 'login') {
        // code ...
}
```

* Toutes les requêtes SQL doivent être écrites sur plusieurs en utilisant une ligne par élément de la requête
```php
<?php
// Mauvaise pratique
$dbsForumCat = 'SELECT id, nom FROM '.FORUM_CAT_TABLE.' ORDER BY ordre, nom WHERE id = "'.$var.'" ';
// Bonne pratique
$dbsForumCat = 'SELECT id, nom 
                FROM '.FORUM_CAT_TABLE.' 
                ORDER BY ordre, nom'
                WHERE id = "'.$var.'" ';
```

### 2.4. Indentation
Les tabulations sont remplacées par **4** espaces

L'indentation à utiliser pour les fonctions et les conditions est décrite plus bas.

## 3. Code 

### 3.1. Variables

* Toutes les variables doivent être nommées en **ANGLAIS**, leur nom  doit être explicite sans pour autant être extrêmement long.
```php
<?php
/* Variable contenant le nombre de Teams */
// Mauvaise pratique
$count = 5;
// Bonne pratique
$nbTeams = 5;
```
* Toutes les variables doivent être nommées en respectant la norme **lowerCamelCase**
* Toutes les variables doivent être déclarées avec un espace de chaque côté de l'opérateur
```php
<?php
$foo = 'bar';
```
**Exception :**
Si plusieurs variables sont déclarées à la suite, les opérateurs doivent être alignés.
```php
<?php
// Mauvaise pratique
$foo = 'bar';
$maVariable = true;
$test = 5;
// Bonne pratique
$foo        = 'bar';
$maVariable = true;
$test       = 5;
```

* Toutes les variables de type string doivent être déclarées avec des simples guillements (quotes)
```php
<?php
// Mauvaise pratique
$foo = "bar";
// Bonne pratique
$foo = 'bar';
```

### 3.2. Constantes

* Toutes les constantes doivent être déclarées en **MAJUSCULES** et les mots doivent être séparés par des underscore
```php
<?php
// Mauvaise pratique
define('_maxNombreTeams', 5);
// Bonne pratique
define('MAX_NB_TEAMS', 5);
```
* Toutes les constantes doivent être préfixées par le mot clé "NK" pour le core et par le nom du module pour les modules.
```php
<?php
// Constante du core
define('NK_NICKNAME', 'Pseudo');
// Constante du module Forum
define('FORUM_TOPICS', 'Sujets');
```

* Les constantes doivent être classées par fonctions d'un module ou par fonctions du core. Elles doivent également être séparées par des commentaires sur plusieurs lignes décrivant la fonction.
```php
<?php
/**
 * french.lang.php
 *
 * Global french language constants
 *
 * @version 1.8
 * @link http://www.nuked-klan.org Clan Management System for Gamers
 * @license http://opensource.org/licenses/gpl-license.php GNU Public License
 * @copyright 2001-2013 Nuked-Klan (Registred Trademark)
 */

defined('INDEX_CHECK') or die ("You can't run this file alone.");

$arrayLang = array(
                 #####################################
                 # Forum - main()
                 #####################################
                'NAVHOME'     => 'Accueil',
                'NAVNEWS'     => 'News',
                'NAVFORUM'    => 'Forum',
                'NAVDOWNLOAD' => 'Téléchargements',
                'NAVTEAM'     => 'Team',
                #####################################
                # Forum - viewForum()
                #####################################
                'NEW_TOPIC'   => 'Nouveau message',
                'REPLY'       => 'Répondre',
                'LAST_THREAD' => 'Sujet précédent',
                'NEXT_THREAD' => 'Sujet suivant'
             );

foreach ($arrayLang as $constant => $translate) {
    if (!defined(constant($constant))) {
        define($constant, $translate);
    }
}
```

### 3.3. Conditions et Boucles

Les conditions de type ternaires sont **INTERDITES** exception faite des ternaires qui n'ont qu'un seul niveau et qu'une seule condition et si la condition est entre parenthèses.

```php
<?php
// INTERDIT
$modEnabled = ($_REQUEST['file'] != 'Admin' && $_REQUEST['file'] != '404' && $_REQUEST['page'] != 'Admin' && (isset($_REQUEST['nuked_nude']) && $_REQUEST['nuked_nude'] != 'Admin')) ? nkIsModEnabled($_REQUEST['file']) : $modEnabled = true;
// Autorisé
$user = (session === true) ? secure() : array(); 
```

Toutes les conditions doivent contenir des espaces comme l'exemple suivant et chaque opérateur doit être mis à la ligne : 
```php
<?php
// Mauvaise pratique
if($expr1){
    // code ...
}else{
    // code ...
}
// Bonne pratique
if ($expr1) {
    // code ...
}
else {
    // code ...
}
```

#### 3.3.1. If / else if / else
```php
<?php
if ($expr1) {
    // if body
} 
else if ($expr2) {
    // else if body
} 
else {
    // else body;
}
```

#### 3.3.2. Switch, case
```php
<?php
switch ($expr) {
    case 0:
        echo 'Résultat 1';
        break;
    case 1:
        echo 'Résultat 2';
        break;
    case 2:
        echo 'Résultat 3';
        break;
    default:
        echo 'Résultat par défaut';
        break;
}
```

#### 3.3.3. Try, catch
```php
<?php
try {
    // code ...
} 
catch (FirstExceptionType $e) {
    // code ...
} 
```

#### 3.3.4. For
```php
<?php
for ($i = 0; $i < 10; $i++) {
    // code ...
} 
```

**IMPORTANT :**
Dans le cas d'une boucle sur un tableau, ne pas utilisé de fonctions dans le for.
```php
<?php
// Mauvaise pratique
for ($i = 0; $i < count($myArray); $i++) {
    // code ...
}
// Bonne pratique
$sizeArray = count($myArray);
for ($i = 0; $i < $sizeArray; $i++) {
    // code ...
}
```

#### 3.3.5. Foreach
```php
<?php
// Foreach sans index
foreach ($array as $value) {
    // code ...
} 
// Foreach avec index
foreach ($array as $key => $value) {
    // code ...
} 
```

#### 3.3.6. While
```php
<?php
while ($test !== false) {
    // code ...
} 
```

#### 3.3.7. Do while
```php
<?php
do {
    // code ...
}
while ($test !== false);
```

#### 3.3.8. Conditions et Boucles dans du code HTML (tpl ou partie affichage)

Les conditions et boucles sans accolades sont autorisées et recommandées lorsque qu'elle se situent dans du code HTML

```php
// Condition if sans accolade
<div class="nkNickname">
<?php
    if(!nkHasVisitor()):
?>
    <img src="upload/User/avatar.jpg" alt="" />
<?php
    endif;
?>
</div>

// Boucle foreach sans accolade
<ul id="nkMainNav">
<?php
    foreach($arrayMenu as $item):
?>
        <li><a href="#">Menu</a></li>
<?php
    endforeach;
?>
</ul>
```


### 3.4. Fonctions

* Toutes les fonctions doivent être nommées en **ANGLAIS**.
* Toutes les fonctions doivent être nommées en respectant la norme **lowerCamelCase**.
* Toutes les fonctions doivent être commentées.
* Toutes les fonctions du core doivent être préfixées du mot "nk"
* Toutes les fonctions doivent être écrites de cette façon :
```php
<?php
// Mauvaise pratique
function foobar($arg1=false, $arg2){
    // code ...
}
// Bonne pratique
function fooBar ($arg1, $arg2 = false) {
    // code ...
}
```

* Toutes les fonctions doivent être appelées de la sorte :
```php
<?php
// Mauvaise pratique
foobar($val1,$val2,$val3);
// Bonne pratique
fooBar($val1, $val2, $val3);
```

NB. : Le typage de paramètre n'est pas autorisé! Les paramètres devront être vérifié et sécurisé dans la fonction.

#### 3.4.1 Les fonctions dans les modules

Les fonctions de formulaire anciennement appelée add_??? et edit_??? doivent désormais être une seule et même fonction et doivent se nommer : 
```php
<?php
/* Pour le module User*/
// Mauvais pratique
function add_user(){
    // code ...
}

function edit_user(){
    // code ...
}
// Bonne pratique
function formUser($id = null){
    // Cette fonction permet l'ajout et l'édition
    // code ...
}
```

Les fonctions de formulaire anciennement appelée send_??? et modif_??? doivent désormais être une seule et même fonction et doivent se nommer : 
```php
<?php
/* Pour le module User*/
// Mauvais pratique
function send_user(){
    // code ...
}

function modif_user(){
    // code ...
}
// Bonne pratique
function sendUser($id = null){
    // Cette fonction permet la validation des formulaires d'ajout et d'édition
    // code ...
}
```

### 3.5. Inclusions

PHP permet d’inclure des fichiers avec quatre instructions distinctes :

* include
* include_once
* require
* require_once

Ces quatre versions correspondent en réalité aux combinaisons de deux variantes :

* require déclenche une erreur et arrête le programme si le fichier inclus n’est pas trouvé. include se contente de provoquer un avertissement.
* les versions «_once » gèrent les risques d’inclusions multiples. Avec include_once (comme avec require_once), PHP s’assure que chaque fichier n’est inclus qu’une seule et unique fois, même si plusieurs demandes sont faites.

Dans la pratique, on utilisera de préférence les instructions require_once et include_once (sauf besoins spécifiques) car elles présentes le maximum de garanties. 
Ces quatre instructions ne sont pas des fonctions. Il ne faut donc pas entourer de parenthèses le nom du fichier appelé.

```php
<?php
// Mauvaise pratique
require('conf.inc.php');
include('nuked.php');
// Bonne pratique
require 'conf.inc.php';
require_once 'conf.inc.php';
include '/includes/libs/NK_mySql.php';
include_once '/includes/libs/NK_mySql.php';
```
### 3.6. Mots Clés True/False/Null

Les mots clés doivent être écrits en minuscules :

```php
<?php
$foo = true;
$bar = false;

if ($user !== null) {
    // code ...
}
```

### 3.7. Requêtes SQL

* Toutes les requêtes SQL doivent être écrites avec des simples guillements (quotes)
* Tous les mots clés SQL doivent être en **MAJUSCULES**
* Tous les champs doivent être en **ANGLAIS** (utiliser le système d'alias de SQL si vous ne souhaitez pas modifier la BDD)
* Chaque segments d'une requête doit être mis à la ligne
* L'utilisation de la variable global $_REQUEST est **STRICTEMENT** interdite, utilisé la variable $_CLEAN (cf. la partie 4. sur la sécurisation)
* Les requêtes imbriquées doivent être indentées à la ligne et entre parenthèses
* Pour faciliter la lecture toutes les requêtes doivent être préfixées de la sorte

    * $dbs -> pour les select
    * $dbi -> pour les insert
    * $dbu -> pour les update
    * $dbd -> pour les delete
    * $dbe -> pour l'execution (mysql_query)
    * $dbc -> pour un count (mysql_num_rows)

* L'écriture d'une requête doit respecter la norme suivante :
```php
<?php
/* Requête normale * /
// Mauvaise pratique
$sql = mysql_query("select id, nom from " . FORUM_TABLE . " WHERE id = ".$_REQUEST['id']." "); 
// Bonne pratique
$dbsForum = "SELECT id, nom AS name
             FROM ".FORUM_TABLE."
             WHERE id = ".$_CLEAN['id']." ";
$dbeForum = mysql_query($dbsForum);

/* Requête imbriquée * /
// Mauvaise pratique
$sql = mysql_query("select id, titre, auteur, (select id from " . USER_TABLE . " WHERE pseudo = auteur) from " . FORUM_MESSAGES_TABLE . " WHERE id = ".$_REQUEST['id']." "); 
// Bonne pratique
$dbsForum = "SELECT id, titre AS title, auteur AS author,
                 (SELECT id 
                  FROM ".USER_TABLE."
                  WHERE pseudo = author) AS authorId
             FROM ".FORUM_TABLE."
             WHERE id = ".$_CLEAN['id']." ";
$dbeForum = mysql_query($dbsForum);
```

## 4. Sécurisation des variables

## 5. Documentation

### 5.1. Commentaires en ligne

### 5.2. Commentaires de fonctions

## 6. Utilisation des CSS

## 7. Processus et actions

