# Wiki VoIP
## Installation
 Le docker compose se trouve dans le dossier Tresor.<br>
 Demarrer le service VoIP en entrant la commande
  > docker-compose up -d voip 

## Configuration
  Les fichiers de configuration du serveur se trouvent dans le dossier ./VOIP/asterisk
  * sip.conf => Configuration génerale du serveur
  * extensions.conf => Configuration des contextes
  * users.conf => Configuration des utilisateurs
  * voicemail.conf => Configuration de la messagerie vocale des utilisateurs
## Maintenance 
## Monitoring
## Troubleshooting
Comme indiqué dans la section "[logfiles]" de notre fichier **loggers.conf**, les différentes erreurs et avertissements du serveur Asterisk seront disponibles dans le fichier de log **messages**. 