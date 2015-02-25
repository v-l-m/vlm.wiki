Cette page a pour but de documenter la récupération et la diffusion des fichiers météos

*Propositions à valider..., le ticket associé est le #21*

1. récupération et constitution des fichiers par le serveur moteur dans un répertoire tmp (voir 'grib' dans vlmtools)
1. diffusion sur les autres serveurs dans un répertoire tmp par
   a. scp + clef publique (en push, donc master->slaves)
   b. wget, comme la recuperation depuis le NOAA, mais en local, cette fois (en pull, donc slaves<-master)
1. copies des nouveaux fichiers la ou il faut. (Pas necessaire dans le cas 2.b.)
1. mise a jour de 'windserver'

l'ensemble de l'ordonnancement de ces opérations seraient gérés par le serveur moteur.
