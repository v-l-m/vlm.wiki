Bienvenue sur le wiki de documentation et de développement de VLM

#Work in progress

Ce wiki est issu de la migration depuis Trac. La liste des pages est à droite, et il reste un travail de reprise et de refonte des liens à faire: 
- [x] Renommer les pages de manière uniforme
- [x] Créer Footer & Sidebar
- [x] Supprimer les pages inutiles
- [ ] Réorganiser le sommaire
- [ ] Ajuster Footer et SideBar

Les travaux en cours pour déplacer Neptune vers Neptune2 sont tracés là : [[Déménagement vers Neptune2|MovingToNeptune2]]

#Contacts

* English speakers welcome, please go to [[EnglishSpeaker]] or mail to dev _at _ virtual-loup-de-mer.org !
* le canal irc #vlm_dev/irc.epiknet.org
* Mailing liste. [https://groups.google.com/forum/#!forum/vlm-devel] (l'inscription sera modérée manuellement)

#Sommaire

Cet espace est destiné à coordonner les efforts de développement de [Vlm](http://virtual-loup-de-mer.org).
* ce wiki, à ne pas confondre avec le wiki documentaire [VlmWiki](http://wiki.virtual-loup-de-mer.org).
* [Aide (en anglais)](https://help.github.com/articles/markdown-basics/) sur la syntaxe du wiki

#Conventions de développement
* [[ConventionsCodeVlm]]
* [[ConventionsGestionDesErreurs]]

#Documentation des modules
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

#Autres Doc
* [[StaticCache]]] : fonctionnement du cache statique du module site.
* [[Playermodele]] : le suivi de l'implémentation des fonctionnalités autour des joueurs.
* [[Deploiement]] & [[SyncJdd]] Synchro jdd de testing (réflexions)
* [[Licensing]] Politique de licence
* [[LoadBalancing]]
* [[SocialNetworks]] Connexion aux réseaux sociaux

* [[Installation]] Installation des composants/de vlm sur l'hébergement de production
* [[Developpement]] Création  d'un environnement de dev (prérequis : savoir faire / avoir fait l'installation supra)

#Production
* [[Piloter la release d'une version|Releasing]]
* [[Faire une maintenance sur le serveur moteur|MaintenanceEngine]] i.e. : pouvoir basculer le moteur sur un serveur de secours
* [[Historique des incidents|HistoriqueSuiviIncident]]

#A classer
* [[Gestion des Wp|Wp]]
* [[Race]] Publication de courses ?
* [[GestionFlotteJoueur]]
* [[Compiler cnvgrib|CompilerCnvgrib]]
* [[OutilsProduction]]
