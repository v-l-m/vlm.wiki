Ce module est destiné à facilité le déploiement et la gestion du serveur de test, ou des serveurs de production..

Pour un aperçu rapide sur l'utilisation , voir DeploiementTesting

Il est destiné à recevoir les fichiers de configuration du jeu. Le subversion ne contient que des fichiers avec extension .dist, destiné à servir d'exemple.

* conf_script : la configuration de hosting lui même. Définit la racine du jeu, l'url, le subversion, et par suite l'ensemble de ce qui est nécessaire aux scripts.
* les autres fichiers sont des modèles de configuration pour le reste

Ce répertoire conf est destiné à être installé dans la racine du jeu.

Il contient les scripts utiles à la gestion :

* maj_module.sh : le script le plus utilisé, qui sert à mettre à jour un module. Cf. DeploiementTesting
* maj_php.sh : le script qui mets à jour tous les modules php (les plus modifiés)
* maj_scripts.sh : script particulier qui met à jour le répertoire de script lui même
* svn_maj_module.sh : outil utilisé par maj_module.sh

* la RecuperationDiffusionMeteo
