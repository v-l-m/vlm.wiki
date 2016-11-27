# 1/ Aller chercher wgrib chez NOAA
* cd ~vlm
* cd tmp
* mkdir wgrib
* cd wgrib
* wget ftp://ftp.cpc.ncep.noaa.gov/wd51we/wgrib/wgrib.tar

# 2/ Extraire le contenu de l'archive
* tar xvf wgrib.tar

# 3/ Compiler
* make

# 4/ prendre un café en attendant....

# 5/ Copier wgrib dans le dossier bin
* cp wgrib ~vlm/bin

et voila :)