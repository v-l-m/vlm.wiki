Bienvenue sur le wiki de documentation et de développement de VLM

#Intro

Cet espace est destiné à coordonner les efforts de développement de [Vlm](http://virtual-loup-de-mer.org).
* ce wiki, à ne pas confondre avec le wiki documentaire [VlmWiki](http://wiki.virtual-loup-de-mer.org).
* [Aide (en anglais)](https://help.github.com/articles/markdown-basics/) sur la syntaxe du wiki

##Contacts

* English speakers welcome, please go to [[EnglishSpeaker]] or mail to dev _at _ v-l-m.org !
* le canal irc #vlm_dev/irc.epiknet.org
* Mailing liste. [https://groups.google.com/forum/#!forum/vlm-devel] (l'inscription sera modérée manuellement)
* Si vous cherchez les points d'entrées sur les outils de vlm, c'est [[par là|Outils]]

##Work in progress

Les travaux en cours pour déplacer Neptune vers Neptune2 sont tracés là : [[Déménagement vers Neptune2|MovingToNeptune2]]

#Plongez dans le code

##Documentation des modules
* [[Module Base|ModuleBase]]
* [[Module hosting|ModuleHosting]]  : ce qui permet de gèrer facilement le serveur de test
* [[Module site|ModuleSite]] qui contient aussi les [[webservices]
* [[Module medias|ModuleMedias]] : contient tous les documents "lourds" (images) utiles à vlm.
* [[Module moteur|ModuleMoteur]]
* [[Module lib/phpcommno|ModulePhpcommon]]
* [[Module lib/vlm-c|ModuleVlm-c]] : une réécriture en C de la gestion du vent et des côtes.
* [[Module grib|ModuleGrib]] : le module qui centralise la récupération des sources de données (vent pour l'instant) externe
* [[Module tests|ModuleTests]] : répertorie les outils de tests du code de vlm
* [[Module jvlm|ModuleJvlm]]
* [[Licensing]] Politique de licence

##Conventions de développement
* [[ConventionsCodeVlm]]
* [[ConventionsGestionDesErreurs]]

##Autres Docs
* [[Gestion des Wp|Wp]]
* [[Race]] Publication de courses ?
* [[GestionFlotteJoueur]]
* [[StaticCache]] : fonctionnement du cache statique du module site.
* [[Playermodele]] : le suivi de l'implémentation des fonctionnalités autour des joueurs.
* [[SocialNetworks]] Connexion aux réseaux sociaux


#Installation
* [[Installation]] Installation des composants/de vlm sur l'hébergement de production
 * [[Compiler cnvgrib|CompilerCnvgrib]]
* [[Developpement]] Création  d'un environnement de dev (prérequis : savoir faire / avoir fait l'installation supra)
* [[LoadBalancing]]
* [[Deploiement]] & [[SyncJdd]] Synchro jdd de testing (réflexions)

#Production
* [[Piloter la release d'une version|Releasing]]
* [[Faire une maintenance sur le serveur moteur|MaintenanceEngine]] i.e. : pouvoir basculer le moteur sur un serveur de secours
* [[Historique des incidents|HistoriqueSuiviIncident]]
* [[OutilsProduction]]