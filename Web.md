# Wiki Web

## Installation manuelle

<p>Lancer les containers docker grâce au fichier docker compose via la commande ci-dessous (cf. Lancement-réseau-... .md). Ce fichier se chargera la lancer et paramétrer chaque container. Veiller à placer les services internes et les services externe de manière séparée ! Si toute fois vous désirez lancer chaque container séparemment par vous même, suivez les étapes suivantes et veillez à vous trouver dans le bon dossier pour chaque service.</p>

### Création des réseaux (si pas encore existants)

        1. Réseau interne (résolveur + SOA interne + DB + site intranet)

            sudo docker network create --driver=bridge --subnet=192.168.0.0/24 --gateway=192.168.0.1 local

        2. Réseau externe (DMZ)

            sudo docker network create --driver=bridge --subnet=192.168.1.0/24 --gateway=192.168.1.1 dmz

### Site intranet

      1. Création de l'image docker à partir du Dockerfile:

           sudo docker build . -t [image name]

       2. Lancer le container:

           sudo docker run -d --net=local --ip=192.168.0.2 --name=[container name] [image name]

### Base de données (local)

        1. Création de l'image docker à partir du Dockerfile:

           sudo docker build . -t [image name]

        2. Lancer le container: 

            sudo docker run -d -p 4200:4200 --net=local --ip=192.168.0.5 --name=[container name] -e MYSQL_ROOT_PASSWORD=sqlpasswd [image name]


        Comme ces commmandes sont plutôt longues à taper, nous conseillons d'utiliser les fichiers docker-compose pour limiter le risque d'erreur

### Sites DMZ

       1. Création de l'image docker à partir du Dockerfile:

           sudo docker build . -t [image name]

       2. Lancer le container:

           sudo docker run -d -p 80:80 -p 443:443 --net=local --ip=192.168.0.3 --name=[container name] [image name]

## Configuration

### DMZ

    1. www -> Placer les fichiers des sites dedans
   
    2. sites-available
       1.  b2b.conf

            <VirtualHost *:80>
            ServerAdmin e.autome@students.ephec.be
            ServerName b2b.wt1-5.ephec-ti.be
            DocumentRoot /var/www/index.php

            <Directory />
                Options FollowSymLinks
                AllowOverride all 
            </Directory>

            <Directory /var/www/>
                Options FollowSymLinks MultiViews
                AllowOverride all 
                Order allow,deny
                allow from all
            </Directory>

            ErrorLog ${APACHE_LOG_DIR}/error.log
            CustomLog ${APACHE_LOG_DIR}/access.log combined

            </VirtualHost>



       2.  portail.conf
   
            <VirtualHost *:80>
            ServerAdmin e.autome@students.ephec.be
            ServerName portail.wt1-5.ephec-ti.be
            DocumentRoot /var/www/index.html

            <Directory />
                Options FollowSymLinks
                AllowOverride all 
            </Directory>

            <Directory /var/www/>
                Options FollowSymLinks MultiViews
                AllowOverride all 
                Order allow,deny
                allow from all
            </Directory>

            ErrorLog ${APACHE_LOG_DIR}/error.log
            CustomLog ${APACHE_LOG_DIR}/access.log combined

            </VirtualHost>

### Intranet

    1. intranet.conf
   
        <VirtualHost *:80>
        ServerAdmin e.autome@students.ephec.be
        ServerName intranet.local.wt1-5.ephec-ti.be
        DocumentRoot /var/www/

        <Directory />
            Options FollowSymLinks
            AllowOverride all 
        </Directory>

        <Directory /var/www/>
            Options FollowSymLinks MultiViews
            AllowOverride all 
            Require all denied
            Require ip 192.168.0.0/24 192.168.2.0/24 192.168.3.0/24 192.168.4.0/24 192.168.5.0/24
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        </VirtualHost>

## Maintenance

    1. Test B2B

        - Via le navigateur ou via la commande elinks : "elinsk b2b.wt1-5.ephec-ti.be"

    2. Test Portail
   
        - Via le navigateur ou via la commande elinks : "elinsk www.wt1-5.ephec-ti.be"

## Troubleshooting

    Une grande partie des commandes doivent s'effectuées dans le container. Pour y entrer faites "sudo docker exec -it [container name] bash".

    1. Accéder aux fichiers de log

        - cd /var/log/apache2
        - ls [pour lister les fichiers]
        - cat [nom du fichier montrer par ls]
