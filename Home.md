Bienvenue sur le wiki de documentation et de développement de VLM

#Work in progress

Ce wiki est issu de la migration depuis Trac. La liste des pages est à droite, et il reste un travail de reprise et de refonte des liens à faire: 
- [x] Renommer les pages de manière uniforme
- [ ] Supprimer les pages inutiles
- [ ] Réorganiser le sommaire

Les travaux en cours pour déplacer Neptune vers Neptune2 sont tracés là : [[Déménagement vers Neptune2|MovingToNeptune2]]

#Sommaire

English speakers welcome, please go to [[EnglishSpeaker]] or mail to dev _at _ virtual-loup-de-mer.org !

Cet espace est destiné à coordonner les efforts de développement de [Vlm](http://virtual-loup-de-mer.org).
Il contient:
* un wiki technique, à ne pas confondre avec le wiki documentaire [VlmWiki](http://wiki.virtual-loup-de-mer.org).

* [Aide (en anglais)](https://help.github.com/articles/markdown-basics/) sur la syntaxe du wiki
* UtiliserSubversion
* Avoir un compte UtilisateurDuTrac
* Avoir un compte UtilisateurDuServeur
* ConventionsCodeVlm
* ConventionsGestionDesErreurs

* Ce site.
* le canal irc #vlm_dev/irc.epiknet.org
* Mailing liste. [https://groups.google.com/forum/#!forum/vlm-devel] (l'inscription sera modérée manuellement)

* [[Module Base|ModuleBase]]
* [[Module hosting|ModuleHosting]]  : ce qui permet de gèrer facilement le serveur de test
* [[Module site|ModuleSite]] qui contient aussi les [wiki:webservices]
* [[Module medias|ModuleMedias]] : contient tous les documents "lourds" (images) utiles à vlm.
* [[Module moteur|ModuleMoteur]]
* [[Module lib/phpcommno|ModulePhpcommon|]
* [[Module lib/vlm-c|ModuleVlmc] : une réécriture en C de la gestion du vent et des côtes.
* [wiki:grib Module grib] : le module qui centralise la récupération des sources de données (vent pour l'instant) externe
* [wiki:tests Modules tests] : répertorie les outils de tests du code de vlm
* [wiki:StaticCache Cache statique] : fonctionnement du cache statique du module site.

* [wiki:playermodele] : le suivi de l'implémentation des fonctionnalités autour des joueurs.
* [wiki:deployment Déploiement] & [wiki:syncjdd Synchro jdd de testing] (réflexions)
* [wiki:Licensing Politique de licence]
* [wiki:LoadBalancing]
* [wiki:SocialNetworks Connexion aux réseaux sociaux]

* [wiki:installation] Installation des composants/de vlm sur l'hébergement de production
* [wiki:developpment] Création  d'un environnement de dev (prérequis : savoir faire / avoir fait l'installation supra)

#Production
* [[Piloter la release d'une version|Releasing]]
* [[Faire une maintenance sur le serveur moteur|MaintenanceEngine]] i.e. : pouvoir basculer le moteur sur un serveur de secours
* [[Historique des incidents|HistoriqueSuiviIncident]

#A classer
* [[Gestion des Wp|Wp]
* [wiki:race Publication de courses]
* [wiki:interface jVLM]

* [[Compiler cnvgrib|CompilerCnvgrib]]
* [[Gestion des utilisateur|GestionUtilisateurs]]
* [[Configuration|ConfigurationServeur]]
* [[Gestionnaires]]
* [[OutilsProduction]]
* [http://dev.v-l-m.org/stats/awstats.pl?config=neptune]
