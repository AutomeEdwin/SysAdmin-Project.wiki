# Wiki Mail

## Installation manuelle

### Récupérer l'image sur Docker Hub

    sudo docker pull  tvial/docker-mailserver:latest

### Créer un script bash pour installer les outils nécessaires

    1. Créer un fichier texte dans lequel vous ajoutez les lignes suivantes (le fichier doit porter l'extension .sh)

        curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; chmod a+x ./setup.sh

        curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist

        curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist

        curl -o env-mailserver https://raw.githubusercontent.com/tomav/docker-mailserver/master/env-mailserver.dist

    2. Rendre ce fichier exécutable et l'exécuter

        chmod +x [nomDuFichier.sh] && ./[nomDuFichier.sh]

        *Vous devriez avoir un noueau fichier .sh appelé "setup.sh"

    3. Lancer le container 

        docker-compose up -d [nomDuContainer]

## Configuration

### Créer des adresses email

    ./setup.sh email add [user@domain] [password]

### Générer des clés DKIM

    ./setup.sh config dkim

    Cette commande génère un fichier config/opendkim/keys/domain.tld/mail.txt . Copier sont contenu dans le fichier de zone de votre SOA externe (n'oubliez pas de le redémarrer pour que les changement deviennent effectifs).

### Activer spamassassin

    Dans le fichier "env-mailserver", trouver la ligne "ENABLE_SPAMASSASSIN" dans la section "Spamassassin section" et mettre la valeur égale à 1.

### Redémarrez le container pour être sur que tout a bien été appliqué

    docker-compose down && docker pull tvial/docker-mailserver:latest && docker-compose up -d [nomDuContainer]

## Maintenance

## Monitoring

## Troubleshooting

    Pour entrer dans le container : sudo docker exec -ti [container name] bash

    1. Fichiers de log

        - cd /var/log/mail
        - ls (pour lister les fichiers)
        - cat [nom du fichier montrer par ls]
