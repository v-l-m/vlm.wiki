Cette page à pour but de documenter la configuration d'un serveur Vlm. Cela peut être nécessaire :
* pour tracer les évolutions de l'hébergement de Vlm lui même
* pour se créer un serveur personnel de développement

Ce qui est décrit est la configuration du serveur de test.

* ~/testing contient l'ensemble du code

Cette partie est largement à complèter.

# Mysql

* NB : une fois crée la base mysql doit être configurée dans le param.php (cf. Paramètrage)

# Php

* Si Vlmc est installé, il faut éditer le php.ini pour inclure le vlmc.so depuis ~/testing/lib/vlmc

# Apache

* Un exemple de configuration du vhost se trouve dans [http://dev.virtual-loup-de-mer.org/vlm/browser/trunk/hosting/conf/apache.vhost.example]
* NB : la section php permet de redéfinir le include_path de php

