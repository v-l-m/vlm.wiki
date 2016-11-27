# # # # # # # # # # 1* Aller chercher wgrib chez NOAA
cd ~vlm
cd tmp
wget ftp://ftp.cpc.ncep.noaa.gov/wd51we/wgrib/wgrib.tar

2/ Extraire le contenu de l'archive
tar xvf wgrib.tar

3/ Compiler
cd grib
make

4/ prendre un café en attendant....

5/ Copier wgrib2 dans le dossier bin
cd wgrib2
cp wgrib2 ~vlm/bin

et voila :)