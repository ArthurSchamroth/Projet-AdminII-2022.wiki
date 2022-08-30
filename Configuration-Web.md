# Configuration du service Web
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
## Commandes pratiques pour le démarrage et la création du service
Afin de construire le container, j'utiliserai la commande `docker build -t test_web .` dans le répertoire du service. Elle permettra de récupérer le dockerfile présent dans le répertoire courant et de créer une image en se basant sur les instructions de ce dernier.<br/>
Afin de démarrer le container à présent, j'utiliserai la commande `docker run -d --name WEB -p 80:80 -p 443:443 -h mes-b1.ephec-ti.be test_web:latest` dans le répertoire courant.<br/>
Une fois les commandes ci-dessus effectuées, le service est correctement démarré et les sites sont accessibles en ligne.
_Schamroth Arthur_