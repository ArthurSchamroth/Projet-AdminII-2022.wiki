# Documentation du service Web
## Présentation de l'organisation des fichiers sur Github
```bash
/
|
--Intranet
         |
         --Database
                  |
                  --database
                           |
                           --database.sql
         |--Dockerfile
|
--Web
    |
    --Code_Sites
               |
               --b2b 
                   |--index.php
               |
               --www
                   |--index.html
    |
    --Config
           |--b2b.mes-b1.ephec-ti.be.conf
           |--default.conf
           |--www.mes-b1.ephec-ti.be.conf
    |--dockerfile
```
Deux dossiers principaux sont ici très importants à utiliser, il s'agit du répertoire Intranet et du répertoire Web.<br/>
L'intranet et plus précisément sa base de données est ici primordiale pour le bon fonctionnement du site b2b fonctionnant en PHP avec MySql.<br/> 
En ce qui concerne le répertoire Web, j'ai décidé de séparer les différentes parties du service en fonction de leur rôle : 
* Le répertoire Code_Site contient ainsi les codes des sites www et b2b du service (index.html est ici le code de la page vitrine et index.php est le code php/mysql permettant l'ajout dynamique de nouveaux produits),
* Le répertoire Config contient les différents fichiers de configuration des sites,
* Le Dockerfile contient ici les différentes étapes de configuration de l'image.

De plus en local, j'ai également créé un répertoire Certificats dans lequel nous retrouvons tous les fichiers importants ainsi que les clés du certificat SSL pour le bon fonctionnement de cet SSL et donc la sécurisation des deux sites.<br/>
![image](https://user-images.githubusercontent.com/49406566/186167477-3153d5e2-4817-4adc-b978-64bdcf3eaca0.png)
## Présentation de l'organisation des fichiers sur le container
```bash
/
|
--etc
    |
    --apache2
            |
            --site-available
                           |--b2b.mes-b1.ephec-ti.be.conf
                           |--www.mes-b1.ephec-ti.be.conf
            |--apache2.conf
|
--var
    |
    --www
        |
        --b2b.mes-b1.ephec-ti.be
                               |--index.php
        |
        --www.mes-b1.ephec-ti.be
                               |--index.html
```
Nous retrouvons ici de nouveaux les codes des sites vitrines et PHP/Mysql mais également un nouveau fichier important, le apache2.conf qui permet tout simplement de configurer le service apache.

## Ajout et modification de site dans le service
Pour ajouter ou modifier un site web sur dans le service web, il suffit de créer/modifier un fichier index.php ou index.html (en fonction du besoin du nouveau site) dans le répertoire /var/www/Nom_Site. <br/>
Une fois cela fait, il faut configurer le virtual hosting de ce nouveau site en créant un nouveau fichier Nom_Site.conf dans le répertoire /etc/apache2/site-available. Pour réaliser ce nouveau fichier conf, on peut se baser sur les deux fichiers déjà existant dans ce répertoire. Pour rappel, voici le contenu d'un de ces deux fichiers.
```docker
// Configuration du port 80 avec redirection automatique vers le https
<VirtualHost *:80>
	ServerAdmin he201779@students.ephec.be                                       # admin responsable du serveur
	ServerName b2b.mes-b1.ephec-ti.be                                            # nom du serveur
	Redirect permanent / https://b2b.mes-b1.ephec-ti.be                          # redirection vers le https
</VirtualHost>

// Configuration du port 443 avec utilisation de l'https et donc du certificat ssl
<VirtualHost *:443>
	ServerAdmin he201779@students.ephec.be
	ServerName b2b.mes-b1.ephec-ti.be
	DocumentRoot /var/www/b2b.mes-b1.ephec-ti.be/                                # liaison vers le code de la page

	SSLEngine on                                                                 # activation du ssl
	SSLCertificateFile /etc/ssl/certs/cert.pem                                   # liaison vers le fichier ssl
	SSLCertificateKeyFile /etc/ssl/certs/cert-key.pem                            # liaison vers la clé ssl
</VirtualHost>
```

Une fois tout cela effectué, il suffit de supprimer le container docker, de recréer son image et de le relancer via les commandes : 
* `docker build -t test_web`,
* `docker run -d --name WEB -p 80:80 -p 443:443 -h mes-b1.ephec-ti.be`.

## Désactivation d'un site
Pour désactiver un site, il suffit de se rendre dans le répertoire /etc/apache2/site-available et d'exécuter les commandes suivantes : 
* `a2dissite __fichierDeConfiguration__`,
* `service apacha2 reload`.
L'avantage de cette manière de faire est qu'elle permet de conserver les fichiers de configurations des sites au lieu de supprimer bêtement ces derniers ainsi que les codes sources des sites. Ici, les différents sites restent tout de même ré-activables.

## Modification de configuration dans le serveur
Pour modifier un quelconque point de configuration dans le service, il suffit de modifier ce dernier et de relancer le serveur apache, pour ce faire j'utiliserai la commande `service apache2 reload`.

## Mise à jour 
Afin de réaliser la mise à jour du serveur web apache, il suffit de lancer les commandes suivantes : 
* `apt-get upgrade apache2` afin de mettre à jour apache,
* `service apache2 restart` afin de relancer le serveur.

## Troubleshooting
Afin de vérifier que le fichier de configuration est correctement syntaxé, nous pouvons utiliser la commande `apachectl configtest`. <br/>
Pour vérifier la bonne ouverture des ports, nous pouvons également utiliser l'utilitaire netstat.<br/>
Néanmoins, ces commandes ne nous permettent pas totalement de débugger en profondeur un bug qui pourrait subvenir, c'est pourquoi il est plus que pratique de consulter les logs du serveur. Ces derniers sont disponibles dans le répertoire /var/log/apache2. Dans ce répertoire, nous retrouvons deux fichiers logs importants : 
* Le access.log, composé de toutes les requêtes effectuées sur le serveur,
* Le error.log, composé de toutes les erreurs rencontrées par le serveur.

## Erreurs rencontrées et fréquentes
### Erreur de configuration
La majorité des erreurs rencontrées proviennent généralement d'une erreur dans les fichiers de configuration des sites, il est ainsi très important de repasser en revue certains points dans les VirtualHosts pour s'assurer de leur bonne intégration : 
* Le ServerName est correct,
* Le DocumentRoot pointe correctement sur le répertoire comprenant le code du site.

### Erreur liée au port
Si le service ne démarre pas sur le port, il est nécessaire de vérifier qu'aucun autre processus est actuellement en train de l'utiliser, pour ce faire nous pouvons utiliser la commande `netstat -a` qui liste les connexion TCP actives ainsi que les connexions TCP et UDP sur lesquelles l'ordinateur est en train d'écouter.<br/>
Une fois le processus trouvé, si processus en train de tourner sur ce port il y a, il suffit d'utiliser la commande `kill __numéroProcessus__` pour arrêter ce dernier.<br/>

### Erreur liée à la base de données
En cas d'échec de connexion et/ou d'échanges à la base de données lors de la mise en place de la page b2b, de multiples outils s'offrent à nous pour débugger les différents bugs éventuels dans le fichier php. <br>

### Erreur liée à un site non activé
En cas de non affichage de nos sites une fois le serveur démarré, il est important de bien vérifier que le site est bien activé ! Pour ce faire, nous pouvons utiliser la commande `a2ensite __fichierConfigSite__ (ici www.mes-b1.ephec-ti.be)` dans le répertoire /etc/apache2/sites-available de apache. Si la réponse obtenue est celle-ci dessous, c'est que le site est correctement activé.<br/>
![image](https://user-images.githubusercontent.com/49406566/186188224-a92fdb83-5f6e-46e7-a11b-41e23637c04d.png)<br/>
Si en revanche, aucun retour n'est obtenu, c'est que l'erreur provenait de cela. Il est à présent opérationnel.

_Schamroth Arthur_