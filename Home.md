Bienvenue sur le wiki de documentation et de développement de VLM

#Intro

Cet espace est destiné à coordonner les efforts de développement de [Vlm](http://virtual-loup-de-mer.org).
* ce wiki, à ne pas confondre avec le wiki documentaire [VlmWiki](http://wiki.virtual-loup-de-mer.org).
* [Aide (en anglais)](https://help.github.com/articles/markdown-basics/) sur la syntaxe du wiki

##Contacts

* English speakers welcome
* le canal irc #vlm_dev/irc.epiknet.org
* Mailing liste. [https://groups.google.com/forum/#!forum/vlm-devel] (l'inscription sera modérée manuellement)
* Si vous cherchez les points d'entrées sur les outils de vlm, c'est [[par là|Outils]]

## Work in progress

- Jabber : [[Jabber]]

# Plongez dans le code
* Installer et configurer un VM de dev
* Installer VSCode (ou un ide de developpement js/npm friendly
* Installer NodeJS depuis le site NodeJS

## Extension recommandées pour VSCode :
* Gulp (installer depuis node (npm install --global gulp-cli puis npm install --save-dev gulp)
* JSLint

## Documentation des modules
* [[Module Base|ModuleBase]]
* [[Module hosting|ModuleHosting]]  : ce qui permet de gèrer facilement le serveur de test
* [[Module site|ModuleSite]] qui contient aussi les [[webservices]
* [[Module medias|ModuleMedias]] : contient tous les documents "lourds" (images) utiles à vlm.
* [[Module moteur|ModuleMoteur]]
* [[Module lib/phpcommno|ModulePhpcommon]]
* [[Module lib/vlm-c|ModuleVlm-c]] : une réécriture en C de la gestion du vent et des côtes.
* [[Module grib|ModuleGrib]] : le module qui centralise la récupération des sources de données (vent pour l'instant) externe
* [[Module clip_gshhs]] : Module de calcul des tuiles pour la cartophie VLM
* [[Module tests|ModuleTests]] : répertorie les outils de tests du code de vlm
* [[Module jvlm|ModuleJvlm]] : Nouvelle interface graphique de jeu
* [[Licensing]] Politique de licence

## Conventions de développement
* [[ConventionsCodeVlm]]
* [[ConventionsGestionDesErreurs]]

## Autres Docs
* [[Gestion des Wp|Wp]]
* [[Race]] Publication de courses ?
* [[GestionFlotteJoueur]]
* [[StaticCache]] : fonctionnement du cache statique du module site.
* [[Playermodele]] : le suivi de l'implémentation des fonctionnalités autour des joueurs.
* [[SocialNetworks]] Connexion aux réseaux sociaux


# Installation
* [[Installation]] Installation des composants/de vlm sur l'hébergement de production
 * [[Compiler cnvgrib|CompilerCnvgrib]]
* [[Developpement]] Création  d'un environnement de dev (prérequis : savoir faire / avoir fait l'installation supra)
* [[LoadBalancing]]
* [[Deploiement]] & [[SyncJdd]] Synchro jdd de testing (réflexions)
* [[SSL_VLM]] Configuration accès SSL pour JVLM et à terme VLM
* [[Upgrade_OS]] Liste des opérations pour la mise à jour du système d'exploitation
* [[Upgrade_PHP7_MySql5.7]] Upgrade php7 et mysql 5.7

# Production
* [[Piloter la release d'une version|Releasing]]
* [[Faire une maintenance sur le serveur moteur|MaintenanceEngine]] i.e. : pouvoir basculer le moteur sur un serveur de secours
* [[Historique des incidents|HistoriqueSuiviIncident]]
* [[OutilsProduction]]