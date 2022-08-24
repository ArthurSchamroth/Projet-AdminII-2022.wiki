# Configuration du prototype
## Présentation Globale et mise en contexte
Ayant initialement commencé ce projet avec un groupe, j'ai dû me réattribuer les services les plus importants afin d'assurer une avancée suffisante dans le projet. Malheureusement, le fait de devoir travailler seul, a grandement limité le nombre de configuration fonctionnelle. En effet, seule deux services sont complètement fonctionnels, il s'agit :
* Du service DNS, service primordial pour le mise en ligne du second service intégré,
* Du service Web. 

On retrouve néanmoins une partie des services internes, effectivement, la base de données étant un élément primordial pour le bon fonctionnement du site b2b, il a été nécessaire de l'implémenter et donc de réaliser une partie du service intranet.<br/>
En ce qui concerne les autres services (VoIP, Mail), certains ont été analysés par les anciens membres du groupe, ou alors analysés par mes soins. Ainsi, le cahier de charges a tout de même été analysé de manière globale.<br/>
Pour rappel, voici le schéma complet du réseau si tous les services avaient été correctement intégrés : [Schéma du réseau WoodyToys](https://github.com/ArthurSchamroth/Projet-AdminII-2022/blob/main/Web/Config/b2b.mes-b1.ephec-ti.be.conf).

## Présentation de l'organisation et des bonnes pratiques du Projet Github
Le repository Github est clairement structuré. Dans la racine du projet, nous retrouvons : 
* Les différents services implémentés représentés par des répertoires spécifiques, à savoir : 
    * Le DNS_Ext, pour le service DNS,
    * L'Intranet, composé uniquement de la base de données (nécessaire à la bonne implémentation du service Web),
    * Le Web.

Dans chaque répertoire, nous retrouvons un Dockerfile ainsi que les différents fichiers de configuration. Également, nous pouvons également retrouver des services plus complexes comme le service Web, où des sous-dossiers sont présents afin de faciliter la compréhension de ce dernier.<br/>
Je me suis également imposé comme principe de réaliser des commits avec un nom bref présentant l'intérêt de ces derniers, ils me permettent de facilement comprendre l'objectif de chacun de ces derniers.<br/>
Également, j'ai essayé de commenter au maximum les différents fichiers afin de faciliter la compréhension de ces derniers en cas de reprise du projet par une personne tiers.

## Présentation de l'organisation du Wiki
Étant seul sur le projet, j'ai eu la possibilité de me fixer des une structure et une marche à suivre pour chacun des différents services.<br/>
Le wiki est assez simple d'utilisation grâce à l'outil de sidebar proposé par Github, celle-ci permet une navigation rapide parmi les différents services ainsi que les différentes étapes de chacun de ces services. <br/>
Une page Home est également prévue afin de présenter la répartition des différentes étapes du projet.<br/>

## Méthode de développement du projet
Afin de réaliser au mieux les différents services de ce projet, j'ai toujours repris plus ou mois le même mode opératoire directement sur le VPS : 
* Se documenter au maximum sur chaque point que je compte aborder afin de savoir dans quoi je me lance,
* Je crée l'arborescence générale du service,
* Je complète les différentes configurations ainsi que le Dockerfile des services,
* Une fois les différents éléments de configuration mis en place, je tente de créer une première fois mon image au moyen de la commande `docker build`, deux possibilités subviennent alors : 
    * Soit l'opération s'est correctement déroulée, l'image est bien créée et je suis prêt à passer à l'opération suivante,
    * Soit une ou des erreurs sont subvenues et je les corriges.
* Une fois l'image correctement créée, je tente de la lancer dans un container au moyen de la commande `docker run`,
* Une fois le container créé, je peux y accéder via deux moyens : 
    * Soit via l'extension VS Code "Docker",
    * Soit via la commande `docker exec -ti __nomContainer__`.
Voici l'aperçu de l'extension Docker dans VS Code pour le service par exemple :
![image](https://user-images.githubusercontent.com/49406566/186260512-a8691c15-51f3-427c-a3d1-5fb72b36779c.png)

* Finalement, je teste l'accessibilité et le bon fonctionnement de mes services au moyen de différentes commandes ou de son accessibilité via des navigateurs.

Tout au long du développement des différents services de ce projet, j'utiliserai l'extension Docker de VS Code qui facilite grandement le travaille dans les containers. Effectivement, on peut facilement se connecter à ces derniers et visualiser les différents fichiers de configurations afin de vérifier que ces derniers soient bien présents. Ainsi, cette extension apporte un réel support visuel aux containers Docker et leurs configurations.

## Suivi d'avancement des différentes étapes
### Base de données
- [X] La base de données SQL est configurée et fonctionnelle, prête à être utilisée pour les connexions du site b2b.
### Service DNS
- [X] DNS mis en place et accessible. Ce service est primordial pour le bon fonctionnement des autres services.
### Service Web
- [X] Mise en place du service Apache
- [X] Mise en place du site statique sur le serveur Apache,
- [X] Mise en place du site dynamique sur le serveur Apache,
- [X] Accessibilité des deux sites via l'adresse IP,
- [X] Délégation du DNS pour les deux sites,
- [X] Accessibilité des deux sites via leurs sous-domaines respectifs,
- [X] Génération et configuration du certificat SSL pour les deux sites,
- [X] Accessibilité des deux sites via le protocole HTTPS.

## Organisation du VPS
Étant seul à réaliser les différents services, j'ai intégré les différents services uniquement sur mon VPS.<br/>
Nous retrouvons ainsi une zone DMZ et un intranet. La DMZ est ici composée du service Web et du service DNS tandis que l'intranet est uniquement composé 

## Présentation des Dockerfiles
### Service DNS
Ce fichier permet d'indiquer à Docker comment configurer correctement l'image test_dns.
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

### Web 
``` docker
FROM php:7.2-apache 

RUN apt update -y && apt upgrade -y
RUN docker-php-ext-install mysqli && docker-php-ext-enable mysqli
RUN apt install openssl

COPY Config/www.mes-b1.ephec-ti.be.conf /etc/apache2/sites-available
COPY Config/b2b.mes-b1.ephec-ti.be.conf /etc/apache2/sites-available

RUN ln -s /etc/apache2/sites-available/www.mes-b1.ephec-ti.be.conf /etc/apache2/sites-enabled
RUN ln -s /etc/apache2/sites-available/b2b.mes-b1.ephec-ti.be.conf /etc/apache2/sites-enabled

RUN mkdir /var/www/www.mes-b1.ephec-ti.be
RUN mkdir /var/www/b2b.mes-b1.ephec-ti.be

COPY /Code_Sites/www/index.html /var/www/www.mes-b1.ephec-ti.be
COPY /Code_Sites/b2b/index.php /var/www/b2b.mes-b1.ephec-ti.be

COPY /Certificats/cert.pem /etc/ssl/certs/cert.pem
COPY /Certificats/cert-key.pem /etc/ssl/certs/cert-key.pem

RUN a2enmod ssl          
RUN service apache2 start
```

Ainsi, nous retrouvons dans ce fichier : 
* L'image sur laquelle nous allons nous baser, ici php 7.2-apache,
* L'installation de certains outils nécessaires pour la bonne connexion à la base de données ou l'utilisation de openssl pour la sécurisation du service,
* La mise en place de la configuration des deux sites sur le serveur,
* Le placement du code source des deux sites sur le serveur,
* La mise en place des certificats des sites sur le serveur,
* Le démarrage d'Apache et du service SSL.

## Commandes utiles 
Pour la bonne implémentation de nouveaux services, il est parfois nécessaire de stopper, lister ou visualiser les services déjà mis en service. Pour ce faire, différentes commandes peuvent être utilisées : 
* Si je souhaite arrête le service courant, je dois me situer dans le répertoire du service et lancer la commande `docker stop`,
* Si je souhaite arrêter un service spécifique, je peux : 
    * Soit utiliser le nom du container via la commande `docker rm __nomContainer__`,
    * Soit utiliser le nom de l'image via la commande `docker rmi __nomImage__`.
* Si je souhaite lister les différentes images créées, je peux utiliser la commande `docker images`,
* Si je souhaite lister les différentes containers créés, je peux utiliser la commande `docker ps`

_Schamroth Arthur_