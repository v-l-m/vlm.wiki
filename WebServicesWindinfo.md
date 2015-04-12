**Webservices windinfo /**

# list.php

Liste des gribs chargés en mémoires

# windgrid.php

Input :
* un timerequest (l'horaire du grib
* une zone (north / south / east / west)
* un stepmultiple (le pas de précision désiré = 0.5°*stepmultiple)

Ouput :
* un tableau de vent
* pas plus de 1000 points distincts


# smartgrib.php

Input :
* une date (référence de grib AAAAMMJJHH)
* une zone (north / south / east / west)
* un step (5 ou 15 suivant la taille des tuiles de vent souhaitées).

Ouput :
* une liste d'url qui permettent d'obtenir les tuiles dans le format : CACHE/gribtiles/SOUTH/WEST/DATE.STEP.grb
 * CACHE est cache.v-l-m.org ou v-l-m.org/cache/
 * exemples : 
   * http://cache.v-l-m.org/gribtiles/20/20/2015041200.15.grb
   * http://v-l-m.org/cache/gribtiles/20/20/2015041200.15.grb
