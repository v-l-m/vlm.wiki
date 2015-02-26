Conventions pour le code de Vlm

#Indentation

L'indentation se fait avec des *espaces* (pas de tabulations)
* il faut utiliser 4 espaces pour indenter :
  * php
  * python
* il faut utiliser 2 espaces pour indenter :
  * html
  * css
* Pour le C, utilisez le mode C emacs (indentation de 2)

#Par language
##php
* OK	
	if (foo) {
	    ...
	} else {
	    ...
	}
* Acceptable
	if (foo) bar();
* Ne pas utiliser
	if (foo)
	    bar();

##css
Exemple :
	#leftcolumn {
	  background-color: #2b597b;
	}

##html

Exemple :
	<foo>
	  <bar>toto</bar>
	</foo>
	

#Validation
* Le code doit passer les validateurs [HTML](http://validator.w3.org/), [CSS](http://jigsaw.w3.org/css-validator/).

#Compatibilités
  * Les navigateurs cible sont :
    * Dernière version de Firefox + Firefox ESR
    * IE >= 8
    * Safari (? : quelle version)
  * Les propriétés CSS spécifiques à certains navigateurs sont à BANNIR, sauf quand elles sont non intrusives et limitées.
  * les exceptions doivent faire l'objet d'un commentaire dans le code source.
