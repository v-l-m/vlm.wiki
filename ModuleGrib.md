Cette page décrit le module _grib_ de Vlm, qui a pour fonction de récupèrer les sources de données externe.

* En l'état, il ne gère que les fichiers de vent du noaa (FIXME : mettre un lien)
* Pour un peu de doc : http://githup.com/v-l-m/vlm/grib/README
* Le module Grib génère des archives depuis 2009 : http://grib.v-l-m.org/archives/
* Le ticket associé est le #21
  1. récupération et constitution des fichiers par le serveur moteur dans un répertoire tmp (voir 'grib' dans vlmtools)
  1. diffusion sur les autres serveurs dans un répertoire par wget, comme la recuperation depuis le NOAA, mais en local, cette fois (en pull, donc slaves<-master)
  1. copies des nouveaux fichiers la ou il faut.
  1. mise a jour de 'windserver'

L'ensemble de l'ordonnancement de ces opérations sont gérés par le serveur principal (celui qui porte le moteur)


