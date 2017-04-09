Cette page décrit les opérations de configuration pour permettre l'accès SSL a VLM.

1/ Installer CertBot (rapidement ceci sera obsolete et aller voir direct chez letsencrypt la solution du jour)
(user vlm)
cd
wget https://dl.eff.org/certbot-auto
chmod a+x certbot-auto

puis 
sudo ./certbot-auto --apache