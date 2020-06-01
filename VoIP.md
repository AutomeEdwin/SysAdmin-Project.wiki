# Wiki VoIP
## Installation
Une première méthode consisterait à télécharger l'image depuis le docker hub du projet
 > docker pull automeedwin/sysadmin-project:voip

La deuxième méthode quant à elle consiste à :<br>

**Créer l'image à partir du DockerFile se situant dans le dossier**
  > docker build -t wt5_voip:latest .

**Lancer le conteneur grace à la commande**
  > docker run -tid --name voip wt5_voip:latest<br>
  > docker run -ti voip

## Configuration
  Les fichiers de configuration du serveur se trouvent dans le dossier ./VOIP/asterisk
  * sip.conf => Configuration génerale du serveur
  * extensions.conf => Configuration des contextes
  * users.conf => Configuration des utilisateurs
  * voicemail.conf => Configuration de la messagerie vocale des utilisateurs

  Aprés chaque modification effectuée dans l'un de ces fichiers, veuillez entrer la commande :
  > systemctl restart asterisk
  
## Troubleshooting
Comme indiqué dans la section "[logfiles]" de notre fichier **loggers.conf**, les différentes erreurs et avertissements du serveur Asterisk seront disponibles dans le fichier de log **/var/log/asterisk/messages**. 