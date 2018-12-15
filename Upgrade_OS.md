*  update
* upgrade
* check diskspace (> 1G /root)
* maj distro in /etc/apt/apt.conf
* update
* upgrade
* distupgrade
* u+x windserver.sh
* reboot??
* relancer windserver.sh à la main si necessaire (sudo ??)
* apache conf ?? https://www.debian.org/releases/jessie/amd64/release-notes/ch-information.en.html#apache-httpd-incomat
* rename all conf in sites-available & enabled
* update certbot (remove rm -rf /opt/eff.org si necessaire)
* apache2ctl configtest et fix
* 	- Créer /etc/apache2/conf.d
* 	update apache2.conf
* 	#LockFile ${APACHE_LOCK_DIR}/accept.lock
* 	Mutex file:${APACHE_LOCK_DIR} default
* ajouter l'extension vlm-c dans php.ini apache PHP extension=/home/vlm/bin/lib/vlmc.so
* maj_module lib/vlm-c
* relancer apache (restart pas reload) et roulaize.
* vérifier les redirects https 
* avoir un site virtualhost et activer le redirect
* regler iridium