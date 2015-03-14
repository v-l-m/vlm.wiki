#Configuration server jabber pour vlm

## Objectif

### Un peu d'historique
VLM n'a pas de messagerie inter-joueur. La gestion des points de contacts a été basiquement mise en place depuis 2012, mais l'interaction reste très faible.
Plusieurs raisons :
- le site est vieux et pas en html5 dynamique, ce qui n'a pas favorisé l'apparition de fonction comme "contacter Untel par email" ou "via facebook"
- les joueurs recherchent souvent un contact sur la base d'un concurrent dans une course
- ils peuvent répugner à mettre à disposition leur id facebook ou mail perso
- la conversation souhaité relève beaucoup du papotage, de team-grouping. Quand il s'agit d'échanger au fond (stratégie de course), le mail trouve naturellement sa place
- la taverne de virtual winds rempli une partie des fonctions en offrant une shootbox et des messages privés

### Pourquoi un chat / une messagerie instantannée, cahier des charges

On veut :
- permettre aux joueurs de dialoguer en 1-to-1
  - incidemment : pouvoir accompagner plus facilement les nouveaux arrivants.
  - idéalement : par clic simple sur le ranking pour dialoguer avec un joueur
  - à minima : en favorisant la recherche d'amis sur la base du boat ou du playername
- permettre aux joueurs de dialoguer autour d'une course (chat de groupe)
  - idéalement : par clic simple en tête de ranking ou sur un icone à côté de ~id d'une course
  - à minima en affichant la liste des "chat de groupe" disponibles.
- de manière transparente (connecté au site de vlm = connecté au chat) (Cf. notion de prebind)
  - idéalement de manière complètement transparente : le chat dans un outil est "cloné" en // dans le site et vice-versa (Cf. carbon)
- en disposant des fonctions d'auto modération (bloquer un user par exemple)
  - idéalement en disposant pour les admins de fonction de modération plus globale
- optionnellement,
  - permettre la gestion de message offline (ou envoi par mail)
  - faire une passerelle IRC (mod_ircd)
  - intégrer avec les quicknews (broadcast aux utilisateurs connectés)
  - en profiter pour gérer une image d'avatar (science fiction)

Dans les tickets :
- #669 : Client web jabber (conversejs ?)
- #793 : Chat interboat (Ticket maître : porte les commits du service jabber)
- #797 : Web service pour identifiants
- #798 : Web service de recherche de joueur
- #799 : Url de prebind

## Documents de référence utilisés / lus
- DNS : http://prosody.im/doc/dns
- PROSODY / DEBIAN :
  - https://wiki.debian.org/fr/InstallingProsody
  - http://feeding.cloud.geek.nz/posts/running-your-own-xmpp-server-debian-ubuntu/
  - https://code.google.com/p/prosody-modules/w/list
- MUC / Conference pour Prosody : http://prosody.im/doc/modules/mod_muc
- bosch : http://prosody.im/doc/setting_up_bosh
- https://code.google.com/p/prosody-modules/wiki/mod_auth_sql
- conversejs :
  - https://github.com/jcbrand/converse.js/releases
  - https://conversejs.org/docs/html/setup.html#an-xmpp-server
- https://github.com/candy-chat/xmpp-prebind-php

# Installation & configuration du serveur jabber #793
## Paramètres :
- url pour le serveur jabber : iridium.v-l-m.org
- url pour les chats de groupes : vhf.v-l-m.org
- adaptation pour testing : ir|vhf.testing.v-l-m.org

## DNS
- Configurer deux CNAME iridium et vhf vers neptune2.v-l-m.org
- Ajouter la déclaration des services jabber

    _xmpp-client._tcp.v-l-m.org 3600 IN SRV 10 100 5222 iridium.v-l-m.org.
    _xmpp-server._tcp.v-l-m.org 3600 IN SRV 10 100 5269 iridium.v-l-m.org.

## PROSODY (exemple pour testing)
- `apt-get install prosody lua-dbi-mysql`
- `openssl genrsa -out /etc/prosody/certs/ir.testing.v-l-m.org.key 2048`
- `openssl req -new -x509 -key /etc/prosody/certs/ir.testing.v-l-m.org.key -out /etc/prosody/certs/ir.testing.v-l-m.org.cert -days 1095`
- `cp /home/vlm/vlmcode/hosting/conf/jabber.v-l-m.org.cfg.lua.dist /etc/prosody/conf.avail/ir.testing.v-l-m.org.cfg.lua`
- adapter les domaines
- `ln -sf /etc/prosody/conf.avail/ir.testing.v-l-m.org.cfg.lua /etc/prosody/conf.d/ir.testing.v-l-m.org.cfg.lua`
- `cp /home/vlm/vlmcode/hosting/conf/prosody.cfg.lua.dist /etc/prosody/prosody.cfg.lua`
- adapter les domaines, et le mot de passe de mysql
- `/etc/init.d/prosody restart`
  - (Optionnel : pour tester en mettant un storage=internal_plain plutôt que sql : `prosodyctl adduser pzia@ir.testing.v-l-m.org`)
- verifier l'ouverture des ports : `telnet testing.v-l-m.org 5222`
- vérifier la présence du serveur bosh en allant à http://ir.testing.v-l-m.org:5280/http-bind
- avtiver mod_proxy `a2enmod rewrite proxy proxy_http`
- configurer le vhost apache (port 80) en copiant la conf dans le vhost vlm

        #Uncomment to enable boch proxy
        RewriteEngine On
        RewriteRule /http-bind$ http://127.0.0.1:5280/http-bind [P]
        <Proxy http://127.0.0.1>
                Allow from all
        </Proxy>

# TODO
- prebind

# TODO LATER
* passerelle irc/jabber avec mod_ircd
* intégration avec les quicks news 
* mod_server_status : pourquoi faire ?
* Faire un /ws/jabber/ ?
* adapter le module de mail offline pour utiliser l'email de contact du joueur
* meilleure intégration vcard ?

# Conversejs : Paramètrage à considérer :
- allow_otr : False pour éviter les problèmes inter-clients ?
- allow_registration : False (pour mémoire)
- auto_list_rooms : True (pour afficher les chat rooms de races, notamment)
- auto_subscribe : True (pour épargner un clic aux joueurs qui pourront toujours blacklister par la suite ?)
- bosh_service_url : Obligatoire pour que ça marche
- message_carbons : True pour permettre de chatter indifférement et en meme temps dans les outils et dans le site
- prebind et prebind url : Pour maintenir la session
- show_controlbox_by_default : A CREUSER
- xhr_user_search et xhr_user_search_url : Pour avoir un annuaire des joueurs (ticket #798)
- allow_logout (NOn documenté : nécessaire pour le prebinding)

