# Changelog 1.7.15
27/01/2016
Last commit : ed170d8aeceb7fd9ce7900dfa038c208bc487a5d

* Fix conflicts between code editor and smilies integration
* Fix for captcha system
* Improve search engine in order to display search link results forum for non visitors
* Implement a repair DB tool for recruit table. Recruit patch and some themes break recruit table, so in order to have to check table NK integrity, this tool has been implemented.
* Fix empty vote 
* Fix bad timezone in update process
* Fix installation process if password is not the same
* Some other minor bug fixes

# Changelog 1.7.14
12/11/2015
Last commit : 6a4120bb23d52787083bb8e2c5223b188a22dcc9

* Fix regarding the last installation / update system

# Changelog 1.7.13
18/10/2015
Last commit : 6a4120bb23d52787083bb8e2c5223b188a22dcc9

* Rewrite installation system
* Add compatibility PHP 5.4
* Add new captcha system
* Fix minor bugs

----------------

# Changelog 1.7.12
28/08/2015
Last commit : 09b44c51c72bc55f05a7902f00822b3c2c3c3258

* Fix bug into log administration
* Fix bug update from version > 1.7.9

----------------
# Changelog 1.7.11
28/08/2015
Last commit : 2cc6d7012e

* Small fix security
* Fix update to new version
* Small bugfixes

----------------


# Changelog 1.7.9
_29/11/2012_
_DERNIER TICKET : 821_

## New functionalities
    [+] News : Ajout d'une variable pour ne récuperer que le timestamp de la date 
    [+] Smiles : Ajout d'un contrôle lors de l'ajout
    [+] Installation : Protection des noms des tables.
    [+] Block RSS : Convertion UTF-8 entities vers ISO-8859-1
    [+] Update : Vérification de la présence du module Contact
    [+] Block Download : Ajout des descriptions
    [+] Download : Mise en place du lightbox Shadowbox.
    [+] CKEditor : Mise en place du Youtube player V3
    [+] Installation : Ajout du mail de l'admin dans les préférences générales
    [+] Installation : Nouvelles images/textes à l'installation
    [+] Admin : Ajout d'un contrôle lors de la prévisualisation
    [+] Calendar/Userbox : Sécurisation des variables
    [+] Forum : Refonte de la fonction Forum/Read
    [+] Forum : Optimisation de plus de 90% la taille de la table forum/read
    [+] User : Refonte de la fonction "mot de passe oublié"
    [+] Core : Ajout d'un contrôle sur la taille de table tmpses
    [+] Core : Détection de l'encryptage de session "suhosin"



## Bug fixes
    [/] Correction de fautes d'orthographe
    [/] Correction de traductions
    [/] Installation : Remise en état de la création du dossier session chez Free
    [/] Block envent : oubli d'un backslash
    [/] News : Correction du lien des images de catégorie
    [/] News : Correction syntaxe pour la date
    [/] Smilies : Correction du bug de l'apostrophe dans le code du smile
    [/] Admin : Modification de la fonction de bannissement
    [/] Installation : Correction des textes du fichier Lisez-Moi
    [/] Textbox : Correction du lien vers profil membre
    [/] War : Correction des screens pour les fichiers joints
    [/] News : Correction de l'affichage de l'image de la catégorie
    [/] Core : Correction du ban des visiteurs
    [/] Forum : Correction de la recherche lorsque le résultat est nul
    [/] Core : Remplacement du caractère 0x
    [/] Vote : Suppression d'un backlash
    [/] Installation : Correction erreurs CHMOD
    [/] Download : Correction erreurs php dans le header
    [/] Installation : Correction fuite de mémoire sur certains hébergeurs
    [/] Installation : Ajout d'un controle lorsque le préfixe est vide
    [/] Core : Ajout d'un contrôle de connexion à la base de données
    [/] Core : Autorisation des caractères spéciaux dans tous les titres
    [/] Stats : Correction lorsque le compteur est nul
    [/] Installation : Correction lors de l'écriture du fichier conf.inc
    [/] Guestbook : Correction syntaxe
    [/] Forum : Correction de bugs de caractères après l'édition
    [/] User : Correction entités html sur le texte d'inscription
    [/] Admin User : Oubli d'un pipeline
    [/] CKEditor : Remplacement des paragraphes par défaut par des sauts de lignes
    [/] Forum : Correction sauts de ligne à chaque édition
    [/] Installation : Correction d'un bug lors de la création du compte administrateur
    [/] Download : prise en charge des niveaux d'admin dans le block
    [/] Recruit : Ajout du contrôle de l'age
    [/] Recruit : Correction entité html dans la charte
    [/] Calendar : Correction affichage anniversaires
    [/] Textbox : Ajout contrôle sur la taille des pseudos
    [/] Forum : Affichage de l'image "noavatar" lorsque l'avatar est vide
    [/] CKEditor : Ajout de la fonction fusionner les cellules sur les tableaux
    [/] User : Correction login
    [/] Extra : Correction du fichier SQL d'installation
    [/] Section : Correction ajout catégorie
    [/] Textbox : Affichage du caractère "+" corrigé
    [/] Admin : Correction d'une erreur lors de l'optimisation sql
    [/] Search : Correction entité html "&"
    [/] Forum : Remise en état de la fonction redimensionnement
 
## Functionalities deleted
    [-] Update : Suppression des conditions inutiles

## Miscellaneous
    [#] Suppression de fichiers inutiles de la librairie html2pdf
    [#] Admin : Nouveau logo NK
    [#] Nouveau fichier sql manuel des EXTRAS



