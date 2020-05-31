# Wiki DNS

## Installation

<p>Lancer les containers docker grâce au fichier docker compose via la commande ci-dessous (cf. Lancement-réseau-... .md). Ce fichier se chargera la lancer et paramétrer chaque container. Veiller à placer les services internes et les services externe de manière séparée ! Si toute fois vous désirez lancer chaque container séparemment par vous même, suivez les étapes suivantes et veillez à vous trouver dans le bon dossier pour chaque service.</p>

### Création des réseaux (si pas encore existants)

        1. Réseau interne (résolveur + SOA interne + DB + site intranet)

                sudo docker network create --driver=bridge --subnet=192.168.0.0/24 --gateway=192.168.0.1 local

        2. Réseau externe (DMZ)

                sudo docker network create --driver=bridge --subnet=192.168.1.0/24 --gateway=192.168.1.1 dmz

### Résolveur
   
        1. Création de l'image docker à partir du Dockerfile:

                sudo docker build . -t [image name]

        2. Lancer le container:

                sudo docker run -d --net=local --ip=192.168.0.2 --name=[container name] [image name]

### SOA interne

        1. Création de l'image docker à partir du Dockerfile:

                sudo docker build . -t [image name]

        2. Lancer le container:

                sudo docker run -d --net=local --ip=192.168.0.3 --name=[container name] [image name]

### SOA externe

        1. Création de l'image docker à partir du Dockerfile:

                sudo docker build . -t [image name]

        2. Lancer le container:

                sudo docker run -d -p 53:53/tcp -p 53:53/udp --net=dmz --ip=192.168.1.2 --name=[container name] [image name]

```diff
- Lors de la création du SOA externe, il se peut qu'une erreur survienne vous indiquant que le port 53 (utilisé par le service DNS) soit déjà occupé. Cela provient du fait qu'un service DNS déjà présent sur votre machine l'utilise. Pour libérer le port saisissez la commande suivant: "sudo systemctl stop systemd-resolved.service". Ensuite relancer le container avec "sudo docker container start [container name]".
```

## Configuration

### Résolveur

1. fichier de configuration (named.conf)

        options {
                directory "/var/bind";

                // Specify a list of CIDR masks which should be allowed to issue recursive
                // queries to the DNS server. Do NOT specify 0.0.0.0/0 here; see above.
                allow-recursion {
                        192.168.0.0/24;#Réseau local
                        192.168.2.0/24;#VLAN Compta
                        192.168.3.0/24;#VLAN Commerciaux
                        192.168.4.0/24;#VLAN Admin
                        192.168.5.0/24;#VLAN Prod
                };

                // If you want this resolver to itself resolve via means of another recursive
                // resolver, uncomment this block and specify the IP addresses of the desired
                // upstream resolvers.
                //forwarders {
                //      123.123.123.123;
                //      123.123.123.123;
                //};

                // By default the resolver will attempt to perform recursive resolution itself
                // if the forwarders are unavailable. If you want this resolver to fail outright
                // if the upstream resolvers are unavailable, uncomment this directive.
                //forward only;

                // Configure the IPs to listen on here.
                listen-on port 53 { any; };
                listen-on-v6 { none; };

                // If you have problems and are behind a firewall:
                //query-source address * port 53;

                pid-file "/var/run/named/named.pid";

                // Removing this block will cause BIND to revert to its default behaviour
                // of allowing zone transfers to any host (!). There is no need to allow zone
                // transfers when operating as a recursive resolver.
                allow-transfer { none; };
        };

        // Briefly, a zone which has been declared delegation-only will be effectively
        // limited to containing NS RRs for subdomains, but no actual data beyond its
        // own apex (for example, its SOA RR and apex NS RRset). This can be used to
        // filter out "wildcard" or "synthesized" data from NAT boxes or from
        // authoritative name servers whose undelegated (in-zone) data is of no
        // interest.
        // See http://www.isc.org/products/BIND/delegation-only.html for more info

        //zone "COM" { type delegation-only; };
        //zone "NET" { type delegation-only; };

        zone "localhost" IN {
                type master;
                file "pri/localhost.zone";
                allow-update { none; };
                notify no;
        };

        zone "127.in-addr.arpa" IN {
                type master;
                file "pri/127.zone";
                allow-update { none; };
                notify no;
        };

        #Zone locale
        zone "local.wt1-5.ephec-ti.be" {
        type forward;
        forwarders { 192.168.0.3; };
        forward only;
        };

        #Zone externe
        zone "wt1-5.ephec-ti.be" {      
                type forward;
                forwarders { 192.168.1.2; };
                forward only;
        };

        #Zone locale reverse
        zone "0.168.192.in-addr-arpa" IN {
        type forward;
        forwarders { 172.168.0.3; };
        forward only;
        };

### SOA interne

1. Fichier de configuration (named.conf)

        options {
                directory "/var/bind";

                // Configure the IPs to listen on here.
                listen-on { any; };
                listen-on-v6 { none; };

                // If you want to allow only specific hosts to use the DNS server:
                allow-query {
                        192.168.0.0/24; #locale
                        192.168.2.0/24; #VLAN Compta
                        192.168.3.0/24; #VLAN Commerciaux
                        192.168.4.0/24; #VLAN Admin
                        192.168.5.0/24; #VLAN Prod
                };

                // Specify a list of IPs/masks to allow zone transfers to here.
                //
                // You can override this on a per-zone basis by specifying this inside a zone
                // block.
                //
                // Warning: Removing this block will cause BIND to revert to its default
                //          behaviour of allowing zone transfers to any host (!).
                allow-transfer {
                        none;
                };

                // If you have problems and are behind a firewall:
                //query-source address * port 53;

                pid-file "/var/run/named/named.pid";

                // Changing this is NOT RECOMMENDED; see the notes above and in
                // named.conf.recursive.
                allow-recursion { none; };
                recursion no;
        };

        #Zone locale
        zone "local.wt1-5.ephec-ti.be" {
        type master;
        file "/etc/bind/local.wt1-5.ephec-ti.be";
        };

        #Zone reverse
        zone "0.168.192.in-addr.arpa" IN {
        type master;
        file "/etc/bind/0.168.192.in-addr-arpa";
        };


2. Fichier de zone interne

        $ORIGIN local.wt1-5.ephec-ti.be.
        $TTL 604800
        @       IN      SOA     ns.local.wt1-5.ephec-ti.be. e.autome.students.ephec.be. (
                                1           ; Serial
                                604800      ; Refresh
                                86400       ; Retry
                                2419200     ; Expire
                                604800 )    ; Negative Cache TTL
        ;

                    IN      NS      ns.local.wt1-5.ephec-ti.be.

        ns          IN      A       192.168.0.2

        intranet    IN      A       192.168.0.4
        db          IN      A       192.168.0.5

3. Fichie de zone reverse

        $ORIGIN 0.168.192.in-addr.arpa.
        $TTL 604800
        @       IN      SOA     ns.local.wt1-5.ephec-ti.be. e.autome.students.ephec.be. (
                                1           ; Serial
                                604800      ; Refresh
                                86400       ; Retry
                                2419200     ; Expire
                                604800 )    ; Negative Cache TTL
        ;

        @               IN      NS      ns.local.wt1-5.ephec-ti.be.

        3               IN      PTR     ns.local.wt1-5.ephec-ti.be.

        4               IN      PTR     intranet.local.wt1-5.ephec-ti.be.
        5               IN      PTR     db.local.wt1-5.ephec-ti.be.

### SOA externe
```diff
- Veillez à bien le séparer du résolveur et du SOA interne
```

1. Fichier de configuration

        options {
                directory "/var/bind";

                // Configure the IPs to listen on here.
                listen-on { any; };
                listen-on-v6 { none; };

                // If you want to allow only specific hosts to use the DNS server:
                allow-query { any; };

                // Specify a list of IPs/masks to allow zone transfers to here.
                //
                // You can override this on a per-zone basis by specifying this inside a zone
                // block.
                //
                // Warning: Removing this block will cause BIND to revert to its default
                //          behaviour of allowing zone transfers to any host (!).
                allow-transfer {
                        none;
                };

                // If you have problems and are behind a firewall:
                //query-source address * port 53;

                pid-file "/var/run/named/named.pid";

                // Changing this is NOT RECOMMENDED; see the notes above and in
                // named.conf.recursive.
                allow-recursion { none; };
                recursion no;
        };

        #Zone locale
        zone "wt1-5.ephec-ti.be" {
        type master;
        file "/etc/bind/wt1-5.ephec-ti.be";
        };

2. Fichier de zone externe

        $ORIGIN wt1-5.ephec-ti.be.
        $TTL 604800
        @       IN      SOA     ns.wt1-5.ephec-ti.be. e.autome.students.ephec.be. (
                                1           ; Serial
                                604800      ; Refresh
                                86400       ; Retry
                                2419200     ; Expire
                                604800 )    ; Negative Cache TTL
        ;
                IN      NS      ns.wt1-5.ephec-ti.be.
                IN      MX  10  mail
        ns      IN      A       51.178.40.8
        ;
        b2b     IN      A       51.178.40.8
        www     IN      A       51.178.40.8
        ;
        mail    IN      A       51.178.41.18
        smtp    IN      CNAME    mail
        imap    IN      CNAME   mail
        mail._domainkey	IN	TXT	([contenu Mail/config/opendkim/keys/domainname/mail.txt]):

## Maintenance

### Utiliser dig pour vérifier le bon fonctionnement du serveur DNS

        - dig [domainName or ip address]

        Exemple: dig wt1-5.ephec-ti.be

        Type de réponse attendue:
        ___________________________________________________
        ; <<>> DiG 9.11.5-P4-5.1-Debian <<>> wt1-5.ephec-ti.be
        ;; global options: +cmd
        ;; Got answer:
        ;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 65025
        ;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

        ;; OPT PSEUDOSECTION:
        ; EDNS: version: 0, flags:; udp: 4096
        ;; QUESTION SECTION:
        ;wt1-5.ephec-ti.be.		IN	A

        ;; AUTHORITY SECTION:
        wt1-5.ephec-ti.be.	3600	IN	SOA	ns.wt1-5.ephec-ti.be. e.autome.students.ephec.be. 1 604800 86400 2419200 604800

        ;; Query time: 89 msec
        ;; SERVER: 8.26.56.26#53(8.26.56.26)
        ;; WHEN: dim mai 31 14:39:20 CEST 2020
        ;; MSG SIZE  rcvd: 109
        __________________________________________________

## Monitoring

### Outil DNSTOP pour des statistiques d'utilisation

        1. Utilisation

                - sudo dnstop {interface-name}

                Commandes utiles pendant le fonctionnement de dnstop (appuyez pendant l'analyse):
                        - d -> Afficher les adresses ip des clients DNS
                        - t -> Afficher les types de requêtes effectuées
                        - ? -> Afficher toutes les commandes possibles

## Troubleshooting

Une grande partie des commandes doivent s'effectuées dans le container. Pour y entrer faites "sudo docker exec -it [container name] bash".

### Vérifier les fichiers de log

        - cat /var/lib/bind/bind.log

### Vérifier le(s) fichier(s) de zone

        -  named-checkconf /etc/bind/named.conf

        S'il y a une erreur dans le fichier de zone, la commande vous l'indiquera dans le terminal autrement elle n'affichera rien.
