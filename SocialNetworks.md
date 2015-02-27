Cette page a pour but de résumer les différents aspects de la connexion de VLM aux réseaux sociaux, ainsi que la gestion des évènements qui y sont postés.

# Facebook

Un post de référence :  http://benbiddington.wordpress.com/2010/04/23/facebook-graph-api-getting-access-tokens/
Ce qui suit présuppose que vous avez un compte administrateur d'une PAGE Facebook VLM.

## Déclarer l'appli

Utiliser l'interface de facebook pour créer une application "Vlm-notify", l'autoriser pour son compte.
Notez son <<Client id>>

## Récupérer un access_token personnel valable pour l'application

L'url suivante autorise l'application à publier sur vos pages, en vous fournissant un access_token valable offline.
https://graph.facebook.com/oauth/authorize?type=user_agent&client_id=<<Client ID de l'application>>&scope=publish_stream,manage_pages,offline_access&redirect_uri=http://v-l-m.org
=> Récupérer le access_token <<access_token de l'admin>> dans l'url (après le #)

## Vérifier que vous vous connectez

https://graph.facebook.com/me?access_token=<<access_token de l'admin>>
=> Devrait vous renvoyer quelques infos sur vous même.

## Récupérer un access token de publication sur la PAGE

https://graph.facebook.com/hughes.bernard/accounts?access_token=<<access_token de l'admin>>
=> Vous trouverez l'access token en face de votre page.

Notez aussi votre <<PAGE ID>> (une série de chiffres qui identifient l'objet)

  curl -F "access_token=<<access token de la page>>" \
       -F "message=Balade dans les caraïbes - Carribean 600 - le 20/02/2012" \
      https://graph.facebook.com/<<PAGE ID>>/feed

# Identi.ca

Vous pourrez utiliser directement vos identifiants de connexion, pas de souci.
NB : Identi.ca n'existe plus en tant que service

# Twitter

* Créer une application, lui donner les droits à votre compte et sur votre page.
* notez sa clef et son secret
* C'est le ticket #674