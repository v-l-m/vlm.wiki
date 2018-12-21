# Maj Wheezie vers Jessie (8/12/18)
## Maj OS
* apt-get update
* apt-get upgrade
* check diskspace (> 1G /root)
* maj distro in /etc/apt/apt.conf (replacer wheezie par jessie)
* apt-get update
* apt-get upgrade
* apt-get distupgrade
## relancer VLM
* u+x windserver.sh
* reboot??
* relancer windserver.sh à la main si necessaire (sudo ne fonctionnant pas pour vlm faire en root, ou lancer les commandes à la main depuis le compte vlm)
* rename all conf in sites-available & enabled
## Maj CertBot
* update certbot (remove rm -rf /opt/eff.org si necessaire)
## Maj Apache
* apache2ctl configtest et fix
* apache conf ?? https://www.debian.org/releases/jessie/amd64/release-notes/ch-information.en.html#apache-httpd-incomat
* Créer /etc/apache2/conf.d
* update apache2.conf
* #LockFile ${APACHE_LOCK_DIR}/accept.lock
* Mutex file:${APACHE_LOCK_DIR} default
* ajouter l'extension vlm-c dans php.ini apache PHP extension=/home/vlm/bin/lib/vlmc.so
* maj_module lib/vlm-c
* relancer apache (restart pas reload) et roulaize.
* vérifier les redirects https 
## fixer prosody
* regler iridium
## Vérifier que tiles_g fonctionne correctement
* Lancer une génération de tile (via force) et vérifier la présence du nouveau fichier
* Recompiler si la génération n'a pas fonctionné
* Vérifier que www-data a bien les droits pour écrire dans ~vlm/cache/gshhstiles