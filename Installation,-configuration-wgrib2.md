1/ Aller chercher wgrib2 chez NOAA
cd ~vlm
cd tmp
wget http://www.ftp.cpc.ncep.noaa.gov/wd51we/wgrib2/wgrib2.tgz

2/ Extraire le contenu de l'archive
gunzip wgrib2.tgz
tar xvf wgrib2.tar

3/ Compiler
cd grib2
make

4/ prendre un café en attendant....

5/ Copier wgrib2 dans le dossier bin
cd wgrib2
cp wgrib2 ~vlm/bin

et voila :)