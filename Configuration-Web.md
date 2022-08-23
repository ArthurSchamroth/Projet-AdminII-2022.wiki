# Configuration du service Web
## Présentation de l'organisation des fichiers
```bash
/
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
J'ai décidé de séparer les différentes parties du service Web en fonction de leur rôle : 
* Le répertoire Code_Site contient ainsi les codes des sites www et b2b du service,
* Le répertoire Config contient les différents fichiers de configuration des sites,
* Le Dockerfile contient ici les différentes étapes de configuration de l'image.

De plus en local, j'ai également créé un répertoire Certificats dans lequel nous retrouvons tous les fichiers important pour le bon fonctionnement du SSL et donc la sécurisation des deux sites.<br/>
![image](https://user-images.githubusercontent.com/49406566/186167477-3153d5e2-4817-4adc-b978-64bdcf3eaca0.png)
