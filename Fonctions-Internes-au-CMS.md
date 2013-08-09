### Gestion des droits d'accès

**ATTENTION**
Les fonctions ci-dessous, s'applique uniquement à l'utilisateur qui exécute le script. Elles ne peuvent pas être utilisé sur des utilisateurs issus de la Base de donnée.

#### nkHasGod()

Cette fonction vérifie si l'utilisateur est membre du groupe "Administrateurs" autrement dit qui a un accès total à tout le CMS.
Renvoi un booléen.

Exemple :
```php
<?php
if (nkHasGod() === true) {
    // Code uniquement pour les administrateurs suprèmes
}
```

#### nkHasMember()

Cette fonction vérifie si l'utilisateur est un utilisateur enregistré.
Renvoi un booléen.

Exemple :
```php
<?php
if (nkHasMember() === true) {
    // Code uniquement pour les utilisateurs enregistrés
}
```

#### nkHasMember()

Cette fonction vérifie si l'utilisateur est un visiteur (pas de compte).
Renvoi un booléen.

Exemple :
```php
<?php
if (nkHasVisitor() === true) {
    // Code uniquement pour les visiteurs
}
```