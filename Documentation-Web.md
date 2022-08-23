# Documentation du service Web
## Présentation de l'organisation des fichiers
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
* Le répertoire Code_Site contient ainsi les codes des sites www et b2b du service,
* Le répertoire Config contient les différents fichiers de configuration des sites,
* Le Dockerfile contient ici les différentes étapes de configuration de l'image.

De plus en local, j'ai également créé un répertoire Certificats dans lequel nous retrouvons tous les fichiers importants ainsi que les clés du certificat SSL pour le bon fonctionnement de cet SSL et donc la sécurisation des deux sites.<br/>
![image](https://user-images.githubusercontent.com/49406566/186167477-3153d5e2-4817-4adc-b978-64bdcf3eaca0.png)