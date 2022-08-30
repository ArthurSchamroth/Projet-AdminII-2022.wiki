# État de configuration du Service DNS.
## Présentation des fichiers de configuration du service.
Tous les fichiers liés à la configuration et la mise en marche du SOA se situent dans le dossier DNS_Externe.<br/>
* le Dockerfile,
* le mes-b1.ephec-ti.be,
* le named.conf.local,
* le named.conf.options.

### Dockerfile
Ce fichier permet d'indiquer à Docker comment configurer correctement l'image de ce service.
``` docker 
FROM ubuntu:20.04
RUN apt update && apt upgrade -y 
RUN apt install bind9 bind9utils bind9-doc dnsutils -y
RUN apt install -y systemctl
EXPOSE 53/udp
EXPOSE 53/tcp
COPY named.conf.local /etc/bind
COPY named.conf.options /etc/bind
COPY mes-b1.ephec-ti.be /etc/bind
CMD ["named", "-g"]
```
On retrouve ainsi dans ce fichier 
* L'image sur laquelle nous allons nous baser (ici Ubuntu 20.04),
* Le lancement de commandes pour mettre à jour les différents paquets ainsi que pour l'installation de bind9 et des différents outils,
* La récupération et le copiage des fichiers de configurations dans les bons répertoires docker,
* L'exposition du port 53,
* Une commande nécessaire pour le bon fonctionnement du container.

### mes-b1.ephec-ti.be
Dans ce fichier, nous retrouvons la configuration des zones comprenant toutes ses options et ses ressources records.

``` docker
;
; BIND data file for mes-b1.ephec-ti.be. zone
;
;$ORIGIN mes-b1.ephec-ti.be.
$TTL 604800
@       IN      SOA     ns.mes-b1.ephec-ti.be. a.schamroth.students.ephec.be. (
                        1           ; Serial
                        604800      ; Refresh
                        86400       ; Retry
                        2419200     ; Expire
                        604800 )    ; Negative Cache TTL

@          IN      NS      ns.mes-b1.ephec-ti.be.

ns          IN      A       51.178.45.190
@           IN      A       51.178.45.190

www         IN      A       51.178.45.190
b2b         IN      A       51.178.45.190
db          IN      A       51.178.45.190
```

### named.conf.local
Nous retrouvons dans ce fichier la déclaration du nom des zones ainsi que leurs fichiers de zone.
``` docker
zone "mes-b1.ephec-ti.be" {
    type master;
    file "/etc/bind/mes-b1.ephec-ti.be";
};
```
* La zone s'appelle ici "mes-b1.ephec-ti.be".

### named.conf.options
Ce fichier permet quant à lui de configurer Bind spécifiquement.
```docker
options {
    directory "/var/cache/bind";
    dnssec-validation auto;
    listen-on-v6 { any; };
    listen-on { any; };
    recursion no;
    allow-query { any; };
    allow-transfer { none; };
};
```
* On retrouve la déclaration et la configuration de base du DNSSec,
* La déclaration d'écoute de toutes les adresses IP,
* La déclaration de non utilisation de récursion,
* Déclaration d'autorisation des requêtes de tout le monde.

Nous aurions pu ici fusionner les deux fichiers named.conf mais nous avons décidé de les diviser pour plus de clarté et de lisibilité.

## Commandes Pratiques.
### Commande de création et de démarrage du container Docker.
Une fois placé dans le répertoire DNS_Externe, les deux commandes permettent de : <br/>
1. Créer une image docker à partir du Dockerfile présent : <br/>
`docker build -t test_dns .`,
2. Démarrer cette image dans un container Docker : <br/>
`docker run -d --name DNS -p 53:53/udp test_dns:latest`.

### Commande de vérification de la configuration.
Une fois placé dans le répertoire /etc/bind dans le shell du container, nous pouvons tester la configuration de notre DNS via ces deux commandes : 
* `named-checkconf`, qui ne retourne rien si le service est correctement configuré.
* `named-checkzone mes-b1.ephec-ti.be. mes-b1.ephec-ti.be`; qui retournera le numéro serial du fichier ainsi qu'un OK si le fichier de zone est correctement intégré.

### Vérification de la connectivité
Depuis n'importe quel PC, le service DNS devrait pouvoir être accessible pour vérifier celà, nous pouvons utiliser les commandes 
* `dig www.mes-b1.ephec-ti.be`, pour vérifier la connectivité au site www,
* `dig b2b.mes-b1.ephec-ti.be`, pour vérifier la connectivité au site b2b. <br/>
Néanmoins, si la connectivité venait à ne pas fonctionner comme prévu, nous pouvons effectuer ces deux commandes en remplaçant peut préciser l'adresse du DNS, `@51.178.45.190 b2b.mes-b1.ephec-ti.be`, si cette commande renvoie une réponse, nous pouvons supposer qu'une erreur de délégation a alors eu lieu.

## Délégation du DNS
Afin de rendre notre DNS accessible par tous, il faut que la zone "ephec-ti.be" possède nos Ressources Records. Pour ce faire, il faut envoyer ces dernières la personne responsable du fichier de zone (ici Madame Van Den Schrieck). 
```
mes-b1.ephec-ti.be.          IN NS                          ns.mes-b1.ephec-ti.be.
ns.mes-b1.ephec-ti.be.       IN A                           51.178.45.190 ; 
```

## Conclusion sur les fonctionnalités
Le service est correctement implémenté, il répond aux différentes attentes d'un tel service. Il est joignable via le port 53 en UDP et TCP, la délégation est correctement implémentée dans la zone parent, il est joignable depuis n'importe quelle console via un dig.<br/>
![image](https://user-images.githubusercontent.com/49406566/186129118-bdee9c63-36ee-4568-8de3-85b2b4e47157.png)<br/>
Le service ne fonctionne cependant pas en IPv6.

_Schamroth Arthur_
