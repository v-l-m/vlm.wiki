Préparation et suivi de la release 0.15 (No more Oil in my chocolatero).

# Préparation J-15

* *Se mettre d'accord sur une date de release_' avec les admins du serveur et les devs (pour que tout le monde soit dispo en cas de problème).'''OK''' le '_05/01/2011*
  * il vaut mieux se mettre d'accord sur une date à court terme (< 10 jours)
* Faire un premier tri dans les bugs qu'il est possible de corriger à court terme et les autres
* *Vérifier_' que testing porte la dernière version du trunk '_OK*
* *Nommer_' le Milestone N+2 et le créer dans trac '_OK : Chammalow*
* *Déclarer_' la version correspondante au milestone dans trac '_OK: 0.17*
* Annoncer la date de release probable sur le forum *OK : http://www.virtual-winds.com/forum/index.php?s=&showtopic=4938&view=findpost&p=218665*
* Créer la page dans le wiki utilisateur quand il y a des modifications importantes à venir. *OK : http://wiki.virtual-loup-de-mer.org/index.php/A_savoir_sur_la_v0.15*

# Tests (RC1) J-7

(une semaine avant)

* *Annoncer_' / demander des tests fonctionnel ou de non régression au comité de course par mail '_~OK*
  * penser à envoyer le lien vers la liste des tickets *OK*
  * éventuellement insister sur certains bugs qui nécessitent plus de tests. *N/A*
* *Demander_' une mise à jour de la traduction sur le forum [http://www.virtual-winds.com/forum/index.php?showtopic=5830&view=getlastpost] en utilisants `./tests/check-translation.sh` '_OK*
* A chaque commit, vérifier que testing est à jour

# Préproduction (RC2) J-1

(A J-1 ou J-2)

* *brancher* la nouvelle version en copiant depuis le trunk
  * ne pas le faire trop tôt, au risque d'avoir a faire beaucoup de merge
  * penser à changer le site/version.txt après avoir branché
* *basculer* alors testing sur cette nouvelle branche
* *Vérifier* que les instruction sont à jour
  * dans base/UPDATE
  * hosting/UPGRADE sont à jour
* *Vérifier_' les  [wiki:releaseHints chausses trappes] d'un upgrade '_OK*
* *Préparer_' le message de communication pour le forum, le pousser dans site/RELEASE (en anglais) '_OK*
* *Mettre à jour_' le milestone dans trac (en français) avec les release notes (en français) '_OK*
* *Poster_' un message sur le forum pour annoncer une possible perturbation. '_OK*
* *Mettre une IC globale_' pour prévenir les joueurs directement sur leur tableau de bord '_OK*

# Release jour J

* *Mail_' aux admins récapitulant les changements à opérer dans la configuration '_OK*
* *Poster_' sur le forum, dans les IC Globales, et sur les chats annoncant le début imminent des travaux. '_OK*
* *assurer_' le suivi de la mise à jour "live" '_OK*
* *annoncer_' la fin de la release sur les chats. '_OK*
* *Fermer_' le milestone sur le trac en reportant les tickets non fermés vers le suivant '_OK*
* *Définir_' la version publiée comme version par défaut dans trac '_OK*

# Communication (post Release)
 
* *publier_' le message d'information sur le forum. '_OK*
* *Mettre à jour_' le message d'IC pour dire que tout s'est bien passé '_OK*
* *relire_' le wiki pour vérification, créer éventuellement les nouvelles fonctions non documentées. '_OK*

# Retour d'expérience

* Mettre à jour les [wiki:releaseHints chausses trappes] *OK*
* Mettre à jour cette page *OK*