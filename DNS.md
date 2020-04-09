# Wiki DNS
## Installation
<p> Lancer les containers docker grâce au fichier docker compose via la commande ci-dessous. Ce fichier se chargera la lancer et paramétrer chaque container. Veiller à placer les services internes et les services externe de manière séparée !</p>

!!! ADD CMD

```diff
- Il se peut qu'une erreur survienne vous indiquant que le port 53 (utiliser par le service DNS) soit déjà occupé. Cela provient du fait qu'un service DNS déjà présent sur votre machine l'utilise. Pour libérer le port saisissez la commande suivant: "sudo systemctl stop systemd-resolved.service". Ensuite relancer le container.
```
## Configuration
### Résolveur
1. fichier de configuration (named.conf)
   
        allow-recursion {
                192.168.0.0/24;#Réseau local
                192.168.2.0/24;#VLAN Compta
                192.168.3.0/24;#VLAN Commerciaux
                192.168.4.0/24;#VLAN Admin
                192.168.5.0/24;#VLAN Prod
        };

        listen-on port 53 { any; };
        listen-on-v6 { none; };

        allow-transfer { none; };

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
   
       listen-on { any; };
       listen-on-v6 { none; };

       allow-query {
		192.168.0.0/24; #locale
		192.168.2.0/24; #VLAN Compta
		192.168.3.0/24; #VLAN Commerciaux
		192.168.4.0/24; #VLAN Admin
		192.168.5.0/24; #VLAN Prod
    	};

        allow-transfer {
		    none;
	    };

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
1. Fichier de configuration

        listen-on { any; };
	    listen-on-v6 { none; };

        allow-transfer {
		    none;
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
        ;
                    IN      NS      ns.wt1-5.ephec-ti.be.
        ;
        ns          IN      A       51.178.40.8
        ;
        b2b         IN      A       51.178.40.8
        portail     IN      A       51.178.40.8
        ;
        mail        IN      A       51.178.41.18
        smtp        IN      CNAME   mail
        imap        IN      CNAME   mail

## Maintenance

1. Vérification du bon paramétrage des SOA et résolveur
   
        dig wt1-5.ephec-ti.be


## Monitoring
## Troubleshooting