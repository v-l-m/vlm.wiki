#Documentation et Todo-list pour migrer Neptune vers Neptune2

##Contexte
On veut migrer :
- les services svn+trac du /home/dev
- les service vlm du /home/vlm
- minimiser le temps d'interruption

##Stratégie de bascule
- [x] STEP 1 : préparation du serveur NEPTUNE2
- [ ] STEP 2 : environnement de dev
- [ ] STEP 3 : installation from scratch du /home/vlm + copie base
- [ ] STEP 4 : tests à réaliser
- [ ] STEP 5 : sync J-1
- [ ] STEP 6 : bascule de l'ip du serveur nouveau (dit NEPTUNE2) sur l'ancienne ip du serveur actuel (dit NEPTUNE2)
- [ ] STEP 7 : Phase de surveillance
- [ ] STEP 8 : shutdown de NEPTUNE

## STEP1 : Préparation Serveur
- [x] install debian (fm)
- [x] rsync du /root/.ssh (fm)
- [x] authorisation de la clef publique du root neptune sur lui meme
- [x] apt-get install rsync : OK
- [x] maj du sytème (apt-get update && apt-get upgrade)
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
* Ajustements conf apache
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
* [x] Association des comptes des membres de vlm au projet Phille, FM, Sbs, spf, pzia... to be continued...
* [x] Conversion des pages wiki trac en markdown avec un peu d'aide du gist https://gist.github.com/somebox/619537
* [x] Import Github avec les auteurs (on ne touche plus à rien)
* [x] Test import wiki dans projet test
* [x] Faire débloquer le quota anti abuse par github pour pouvoir poster 3000 commentaires + les tickets sans se faire virer
* [x] Copier le MOVE dans trunk
* [x] Importer les tickets+comments+milesones+tags dans le projet 'vlm' (NB : les assignee doivent exister dans le projet)
* [x] Importer le wiki une fois le projet 'vlm' stabilisé
* [ ] Convertir les fichiers INSTALL, README, etc... en .md
* [x] Mettre en place bot irc #769
* [x] Déplacer MOVE dans le wiki
* [x] Faire le mail sur la mailing liste
* [x] Bloquer les comptes du trac+svn sur Neptune 1

###Redirections
* [x] Créer une redirection de http://dev.v-l-m.org vers http://v-l-m.github.io/vlm/
* [x] nettoyer le /home/dev + tar -cvf /root/dev.vlm.tar.gz /home/dev

###Autres services de dev
* [ ] Installer awstats

## STEP3 : Installation VLM
* [x] Relire : http://dev.virtual-loup-de-mer.org/vlm/wiki/installation
* [x] Suivre la doc (en s'aidant de la conf /etc/ précédente) pour catcher les manques
* [ ] Mettre à jour INSTALL en parallèle
  * [x] Attention : faire un base/scripts/dump-alive.sh a une heure creuse et entre 2 runs principaux du moteur
* [x] Ajuster le script de déploiement pour github (et le script install.sh)
* [x] Modifier les références au site dev.v-l-m.org (Cf. #771)
* [ ] Importer les clefs ssh pour l'user vlm
* [x] Paramètrer neptune2 dans apache en plus des autres
* [ ] Tester Sync histpos - Cf. #770
  * [x] Ajuster taille fs #770
  * [x] sur Neptune1 base/scripts/dump-history.sh (attention à l'espace disponible, il faut plusieurs Go)
  * [ ] Désactiver les logs binaires, Importer le dump-history, réactiver les logs binaires
* [ ] Comparer les fichiers de ~/conf entre les 2 serveurs
* [x] Tester avec un client en changeant son /etc/hosts
* [ ] Vérifier cohérence des gshhs vs .dat pour les tiles @stephpen #772
* [x] Rsync archives gribs
* [x] Vérifier le paramètrage du vhost grib.v-l-m.org
* [ ] Vérifier le paramètrage des vhosts de cache

## STEP4 : TESTS, TESTS, TESTS
* [ ] Test d'import de course depuis testing @Phille @Sbsrouteur
* [ ] Test de mails par @pzia
* [ ] Test de publication de news à faire par @pzia
* [ ] Test des outils:
  * [ ] Frogtools
  * [ ] QtVlm @maitaivw
  * [ ] SbsRouteur @sbsrouteur
  * [ ] MobiVLM
  * [ ] Autres ?

## STEP5 : Sync J-1

(permettra de documenter ce qu'il y a faire comme sync "just in time")
* [ ] Resync
  * [ ] désactiver le dbclean ?
  * [ ] alive et history
* [ ] Check
  * Taille des fichiers gribs sur Neptune 2 vs Neptune 1
* [ ] ? Backup serveur via sauvegarde hébergement @fm

## STEP6 : BASCULE
* [ ] Reboot du serveur NEPTUNE2
* [ ] Arrêter les crons sur NEPTUNE et NEPTUNE2
* [ ] Passer les instances VLM en maintenance sur les 2 serveurs **Début Indispo**
* [ ] Sync finale
  * [ ] Sync dump-alive
  * [ ] Sync de l'historique des positions
  * [ ] Sync gribs
* [ ] Bascule IP
* [ ] Changement des paramètres (réactivation des mails, etc...)
* [ ] Redéploiement en terminant par site
* [ ] Sortie de la maintenance pour NEPTUNE2 **Fin indispo**
* [ ] Relance des crons
* [ ] Test de publication news
* [ ] Annonce sur le forum


## STEP7 : 
* [ ] Vérifier la publication des news
* [ ] Vérifier l'import de course la première fois
* [ ] Vérifier les envois de mails
* [ ] Import de course en réel
Quoi surveiller d'autre ?

##STEP 8
* [ ] Anoncer sur le forum
* [ ] Fin de Neptune (so long)

