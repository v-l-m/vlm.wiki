Cette page décrit le contenu du module test et une brève doc sur son usage.

Ces outils sont destinés à vérifier la cohérence des traductions de VLM.

Pour l'utiliser,
* vérifier que la variable VLMRACINE est correctement définie
  * sinon la définir (en bash) : `VLMRACINE=/path/de/la/racine/`
* se placer dans le répertoire `tests`
* `./check-translation.sh` > result.txt
* le fichier result.txt contiendra la liste des clefs potentiellement manquantes ou erronées.

Certaines clefs sont des fausses erreurs (par exemple, la traduction de tcv est tcv dans toutes les langues ;)).
Il suffit d'ajouter dans le fichier php ces clefs pour qu'elles ne ressortent plus.

FIXME