**Paramètres** :

string _$module_ : Le nom du module courant.


**Valeur de retour** : Aucune


***


Initialise les données par défaut de la librairie nkTemplate.

Si _$module_ n'est pas défini (_null_), il n'y a pas aucun design de page (_none_).

Sinon, par défaut, le design de page complet est utilisé (_fullPage_)

Par défaut, l'interface défini est _frontend_, sauf si le module est _Admin_ ou si la page est _admin_, _backend_ est utilisé.

Si l'interface défini est _backend_, la fonction _nkTemplate_adminInit_ est executé.