Paramètres :

string $module : Le nom du module courant.


Valeur de retour : Aucune


Initialise les données par défaut de la librairie nkTemplate.

Si **$module** n'est pas défini (**null**), il n'y a pas aucun design de page (**none**).

Sinon, par défaut, le design de page complet est utilisé (**fullPage**)

Par défaut, l'interface défini est **frontend**, sauf si le module est **Admin** ou si la page est **admin**, **backend** est utilisé.

Si l'interface défini est **backend**, la fonction **nkTemplate_adminInit** est executé.