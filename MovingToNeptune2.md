Documentation et Todo-list pour migrer Neptune vers Neptune2

##Contexte
On veut migrer :
- les services svn+trac du /home/dev
- les service vlm du /home/vlm
- minimiser le temps d'interruption

##Stratégie de bascule
- [x] STEP 1 : préparation du serveur NEPTUNE2
- [x] STEP 2 : environnement de dev
- [x] STEP 3 : installation from scratch du /home/vlm + copie base
- [ ] STEP 4 : tests à réaliser
- [x] STEP 5 : sync J-1 (Bascule à blanc)
- [ ] STEP 6 : Bascule
- [ ] STEP 7 : Phase de surveillance
- [ ] STEP 8 : Shutdown de NEPTUNE

## STEP1 : Préparation Serveur
- [x] install debian (fm)
- [x] rsync du /root/.ssh (fm)
- [x] authorisation de la clef publique du root neptune sur lui meme
- [x] `apt-get install rsync`
- [x] maj du sytème : `apt-get update && apt-get upgrade`
- [x] rsync du /etc/ dans /root/etc/ for the record : `rsync -avz root@neptune.v-l-m.org:/etc /root/` (mis dans /root/sync-etc.sh)
- [x] Script de comparaison des paquets installés dans /root/cmp-dpkg.sh
- [x] Passer le serveur en UTC `dpkg-reconfigure tzdata`
- [x] ntp client `apt-get install ntpdate && ntpdate-debian`

## STEP2 : Préparation dev.v-l-m.org
###Prérequis
* [x] Création du user dev (uuid : 1001)
* [x] Rsync du /home/dev de Neptune vers Neptune2 `rsync -avz root@v-l-m.org:/home/dev/* /home/dev/` dans /root/sync-dev.sh

### Migration (avortée) de svn+trac
* [x] Relire : http://dev.virtual-loup-de-mer.org/vlm/wiki/ConfigurationServeur
* [x] Ajustements conf svn :
  * [x] suppression du post-commit hook pour le bot cia (cause des lenteurs en commit)
* [x] Ajustements conf apache
  * [x] copie de la conf apache de dev dans sites-available
  * [x] a2ensite dev.virtual-loup-de-mer.org
  * [x] apt-get install apache2
  * [x] a2enmod dav
  * [x] apt-get install libapache2-svn
  * [x] a2enmod authz_svn
  * [x] apt-get install python-setuptools trac trac-accountmanager

### Remise à l'identique
  * [x] a2dissite dev.virtual-loup-de-mer.org
  * [x] apt-get remove libapache2-svn
  * [x] apt-get remove python-setuptools trac trac-accountmanager

### Migration vers GitHub de dev.v-l-m.org
* [x] Test import dans github du svn
  * ... mais pb d'attribution de certains commits (ceux de paparazzia par exemple ;))
* [x] Test import trac avec trac2github
  * ... mais pb de dispositif anti-abuse
  * A ajuster (tempo de 4 secondes + bugfix sur les commentaires)
* [x] Association des comptes des membres de vlm au projet: 
  * [x] Owners : Phille, FM, Sbs, spf, pzia
  * [x] Dev : Stephpen, Maitai ... to be continued
* [x] Conversion des pages wiki trac en markdown avec un peu d'aide du gist https://gist.github.com/somebox/619537
* [x] Import Github avec les auteurs (on ne touche plus à rien)
* [x] Test import wiki dans projet test
* [x] Faire débloquer le quota anti abuse par github pour pouvoir poster 3000 commentaires + les tickets sans se faire virer
* [x] Copier le MOVE dans trunk
* [x] Importer les tickets+comments+milesones+tags dans le projet 'vlm' (NB : les assignee doivent exister dans le projet)
* [x] Importer le wiki une fois le projet 'vlm' stabilisé
* [x] Mettre en place bot irc #769
* [x] Déplacer MOVE dans le wiki
* [x] Faire le mail sur la mailing liste
* [x] Bloquer les comptes du trac+svn sur Neptune 1
* [x] Redirection vers github depuis Neptune1

###Redirections et backups
* [x] Créer une redirection de http://dev.v-l-m.org vers http://v-l-m.github.io/vlm/
* [x] nettoyer le /home/dev + tar -cvf /root/dev.vlm.tar.gz /home/dev
* [x] Backup local du tar.gz for the record

## STEP3 : Installation VLM
###Installation de base
* [x] Relire : http://dev.virtual-loup-de-mer.org/vlm/wiki/installation
* [x] Suivre la doc (en s'aidant de la conf /etc/ précédente) pour catcher les manques
* [x] Attention : sur neptune1 faire un base/scripts/dump-alive.sh a une heure creuse et entre 2 runs principaux du moteur
* [x] Ajuster le script de déploiement pour github (et le script install.sh)
* [x] Modifier les références au site dev.v-l-m.org (Cf. #771)
* [x] Importer les clefs ssh pour l'user vlm depuis Neptun1
* [x] Créer une clef pour l'user vlm@neptune2 `ssh-keygen -t rsa -C "vlm@v-l-m.org"` et l'autoriser dans vlm@neptune1
* [x] Paramètrer neptune2 dans apache en plus des autres
* [x] Tester avec un client en changeant son /etc/hosts
* [x] Prendre les gshhs de neptune1  `rsync -avz vlm@v-l-m.org:/home/vlm/vlmdatas/gshhs /home/vlm/vlmdatas/` et redéployer maps
* [x] rsync archives gribs **FIXME : Doc or script**
* [x] Vérifier le paramètrage du vhost grib.v-l-m.org
* [x] Vérifier le paramètrage des vhosts de cache (cache, c1, c2, ...)
* [x] Installation client mail `apt-get install mailutils`
* [x] Reconfiguration exim `dpkg-reconfigure exim4`
* [x] Curl pour les notifications twitter et facebook `apt-get install curl php5-curl`
* [x] Mettre à jour Installation.md sur le wiki et le copier dans INSTALL

### Vérifier la configuration
* [x] Comparer les fichiers de ~/conf entre les 2 serveurs et reporter dans hosting/conf pour améliorer les .dist
* [x] Comparer le tuning /etc
  * [x] Reprendre : `/etc/apache2/mods-available/disk_cache.conf`
  * [x] Reprendre : `/etc/default/apache2`
  * [x] `apache.conf` :

        Timeout     60

        #Prefork MPM
        StartServers             10
        MinSpareServers           5
        MaxSpareServers          10
        ServerLimit	            512
        MaxClients              256
        MaxRequestsPerChild     255

  * [x] /etc/sudoers
* [x] module status cleaning
* [x] Taille des fichiers gribs sur Neptune 2 vs Neptune 1

### Le cas histpos : test de stratégie
* [x] Ajuster taille fs #770 de mysql
* [x] Sur Neptune1
  * [x] Modifier le dump-history avec --no-create-info
  * [x] `~/vlmcode/base/scripts/dump-history.sh` (attention à l'espace disponible, il faut plusieurs Go)
* [x] Désactiver les logs binaires
* [x] Créer histpos vide 

    CREATE TABLE histpos_tmp (
      `time` bigint(20) DEFAULT NULL,
      `long` double DEFAULT NULL,
      `lat` double DEFAULT NULL,
      `idusers` int(11) NOT NULL DEFAULT '0',
      `race` int(11) DEFAULT NULL,
    KEY idu_race_time (`idusers`,`race`,`time`)
    ) ENGINE=MyISAM DEFAULT CHARSET=latin1;

* [x] Import données

    cd ~/vlmcode/base/scripts
    scp vlm@v-l-m.org:/home/vlm/vlmcode/base/scripts/vlmdump-history.sql.gz ./
    ./importdump.sh vlmdump-history.sql.gz

* [x] Réactiver les logs binaires

## STEP4 : TESTS, TESTS, TESTS
* [x] Test d'import de course depuis testing @Phille @Sbsrouteur
* [x] Test de mails par @pzia
* [x] Test de publication de news à faire par @pzia
  * [x] Irc
  * [x] Mail
  * [x] Twitter
  * [x] Facebook
* [ ] Test des outils:
  * [ ] Frogtools
  * [ ] QtVlm @maitaivw
  * [ ] SbsRouteur @sbsrouteur
  * [ ] MobiVLM (pas sur que ce soit possible)
  * [x] Jvlm avec tiles locaux @paparazzia

## STEP5 : Bascule à blanc J-1 et préparation

###Bascule à blanc
* ~/sync1.sh : 40"
  
###Préparation Bascule
* [x] Sur Neptune1 :
  * [x] Renommer histpos en histpos2
  * [x] Recréer histpos vide
  * [x] Exporter histpos2
* [x] Sur Neptune2 :
  * [x] Arrêt des binary logs
  * [x] Créer histpos2 vide
  * [x] Importer les données Neptune1
* [ ] Reboot du serveur NEPTUNE2 @fmicaux
* [ ] Backup serveur via sauvegarde hébergement @fmicaux
* [x] Backup des fichiers histpos historiques en local
* [x] Préparation bascule IP & DNS (TTL) @fmicaux & communication IP de l'ex Neptune à sbs & paparazzia
* [x] Préparer les messages utilisateurs
* [x] Neptune1 : modules_status cleaning.
* [x] Release notes
* [x] Brancher la 0.25 et en conséquence le fichier conf_script


## STEP6 : BASCULE
###Amont (avant 22h)
* [x] Presync des positions à T-15 min
  * [x] Neptune1 : Alterer temporairement `./base/scripts/dump-history.sh` pour histpos2
  * [x] Neptune1 : `RENAME TABLE histpos2 to histpos3;`
  * [x] Neptune1 : `RENAME TABLE histpos to histpos2; CREATE TABLE histpos like histpos2;`
  * [x] `./sync1.sh`
  * [x] Neptune1 : Rétablir dump-history.sh pour histpos
* [ ] Changement des paramètres (réactivation des mails, etc...)
* [ ] Arrêter les crons sur NEPTUNE2
* [ ] `DELETE FROM histpos;`
###Au top !
* [ ] Stop les crons sur NEPTUNE1 **Début indispo**
* [ ] `~/sync1.sh` (1min)
* [ ] Bascule IP (1min)
* [ ] (en root) `~/syncroot.sh` (Remise des binary logs pour mysql et mysql restart et apache restart)
* [ ] Relance des crons **Fin indispo**
* [ ] `RENAME TABLE histpos histposnew; RENAME TABLE histpos2 histpos;`
* [ ] `INSERT INTO histpos SELECT * FROM histposnew;`


###Aval
* [ ] Publication news "Changement du serveur terminé"
* [ ] Annonce sur le forum

## STEP7 : Vérifications 
* [ ] Vérifier la publication des news
* [ ] Vérifier l'import de course la première fois
* [ ] Vérifier les envois de mails

##STEP 8 : The end
* [ ] Anonce sur le forum
* [ ] Fin de Neptune (so long)

##STEP 9 : Bonus
* [ ] Installer awstats
* [ ] Mieux utiliser les fonctions d'hébergement de github (utiliser un cname de dev.v-l-m.org vers leur hébergement)
* [ ] Passage en gshhs 2.3.3 @stephpen #772
* [ ] Passer en 0.25 pour les gribs #777
* [ ] Mettre mysql dans le sudoer de vlm
* [ ] FTR : mettre les scripts de sync dans hosting/sync
* [ ] Reprendre les points restants de la doc 
  * [ ] difference  php.ini à expertiser (serialize_precision - gd.jpeg_ignore_warning = 0)
  * [ ] copier les scripts de sync dans sync/hosting?
* [ ] Release "Stick Lips Reloaded" sur la branche 0.25
