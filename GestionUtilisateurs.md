La gestion des utilisateurs,  ou plutôt des développeurs comporte au moins 2 niveaux.

* Ils ont accès en ssh
* ils font parti du groupe devvlm
* les usernames sont réels

Ils sont créés par fm

# Description

* ils ont accès en modification sur le trac
* ils ont accès en modification sur les subversions
* ils sont créés par un AdministrateurTrac (actuellement fm & paparazzia)

# Mode opératoire

* Création via l'interface du trac ou via htpasswd sur le fichier ~/conf/svn.htpasswd
* Rajouter l'utilisateur dans le groupe dev des fichiers ~/conf/*.perm

