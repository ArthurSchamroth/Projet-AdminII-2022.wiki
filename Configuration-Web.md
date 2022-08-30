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

### Présentation database.sql
```sql
CREATE DATABASE DataBase_Woody;

CREATE USER admin IDENTIFIED WITH mysql_native_password BY 'PasswordDB';

GRANT ALL PRIVILEGES ON DataBase_Woody.* TO 'admin'@'%';

USE DataBase_Woody;

CREATE TABLE `table_jouets` (
    `id_jouet` INTEGER NOT NULL AUTO_INCREMENT,
    `nom_jouet` VARCHAR(128) NOT NULL,
    `description_jouet` TEXT NOT NULL,
    `prix_jouet` DECIMAL(8, 2) NOT NULL,
    CONSTRAINT pk_jouet PRIMARY KEY(id_jouet)
);

INSERT INTO `table_jouets` (`nom_jouet`, `description_jouet`, `prix_jouet`) VALUES
('Bateau', "Un joli bateau pour aller sur l'eau.", 19.99),
('Voiture', "Une jolie voiture pour aller sur la route.", 29.99),
('Avion', "Un joli avion pour aller dans les airs.", 59.90)
```
Nous retrouvons ainsi dans ce fichier l'ensemble des différentes commandes pour l'initiation de la base de données et la configuration de la table de cette dernière. Dans l'ordre nous avons : 
* La création de la base de données "DataBase_Woody",
* La création d'un utilisateur admin ainsi que de son mot de passe,
* L'attribution de tous les privilèges aux utilisateurs administrateur,
* La sélection de la base de données "DataBase_Woody",
* La création de la table "table_jouets" reprenant tous les objets de l'entreprise avec leurs différentes propriétés,
* L'insertion de données initiales dans la base de données.

### Présentation Dockerfile DB
```bash
# Récupération d'une image mysql de base 
FROM  mysql:8.0.30-debian

# Mise à jour globale
RUN apt update && apt-get upgrade -y 

# Récupération de la création et de la configuration de la base de données MySql.
COPY ./database/ /docker-entrypoint-initdb.d/
```

### Présentation index.php
```php
<?php;

// On crée la connexion (les variables servername, username, password et dbname sont des variables stockées uniquement local pour des raisons de sécurité.
$conn = new mysqli($servername, $username, $password, $dbname);

// On vérifie la connexion
if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

// Vérification du formulaire
if(isset($_POST["submit"])){
  if(!empty($_POST)){
    if(
      isset($_POST["article"], $_POST["description"], $_POST["prix"])
      && !empty($_POST["article"]) && !empty($_POST["description"]) && !empty($_POST["prix"])
    ){
      // formulaire complet
      $article = $_POST["article"];
      $prix = $_POST["prix"];
      $description = $_POST["description"];
  
      // on écrit et exécute la requête
      $sql = "INSERT INTO `table_jouets` (nom_jouet, description_jouet, prix_jouet) VALUES (?, ?, ?)";
      $query = $conn->prepare($sql);
      $query->bind_param("ssi", $article, $description, $prix);
      $query->execute();
  
    }
  }
}

?>

<h1>Bienvenue sur le site B2B de Woody Toys</h1>

<h3>Voici les articles déjà enregistrés dans la base de données :</h3>
<?php
// on exécute une requête mysql permettant de récupérer les différents objets stockés dans la base de données et de les afficher sur la page
$query = "SELECT * FROM table_jouets";  
        $affichage = mysqli_query($conn, $query);
        
        while ($row = mysqli_fetch_array($affichage)) {
            echo $row['id_jouet'] . ': ' . $row['nom_jouet'] . ' <br /> Description : ' . $row['description_jouet'] . ' <br />Prix : ' .$row['prix_jouet'] . '€ <br /><br/>';
        }
?>

<h3>Voici un formulaire pour ajouter de nouveaux articles dans la base de données :</h3>

<form method="post">
  <div>
    <label for="article">Article :</label><br/>
    <input type="text" name="article" id="article">
  </div>
  <div>
    <label for="description">Description :</label><br/>
    <textarea name="description" id="description"></textarea>
  </div>
  <div>
    <label for="prix">Prix (En euros) :</label><br/>
    <input type="number" name="prix" id="prix"> 
  </div>
  <input name="submit" type="submit" value="Envoyer">
</form>
```
Ainsi, nous retrouvons dans ce fichier PHP différentes sections, celles-ci sont commentées directement dans le code mais voici un bref résumé : 
* Dans un premier temps, nous élaborons la connexion à la base de données et nous vérifier le bon accès à cette dernière,
* Puis nous intégrons un système de vérification du formulaire et nous récupérons les valeurs des champs de ce dernier,
* Nous exécutons ensuite la requête d'envoi vers la base de données en séparant les valeurs récupérées de la requête directe pour des questions de sécurité,
* Ensuite nous gérons tout ce qui concerne l'affichage statique et dynamique de la page dans des balises php ou via l'html.

### Présentation index.html
```html
<DOCTYPE html>
    <html lang="fr">
        <head>
            <meta charset="utf-8">
            <title>WoodyToys MES-B1</title>
        </head>
        <body>
            <h1>Bienvenue sur le site public de WoodyToys</h1>
        </body>
    </html>
```
Dans ce fichier, nous retrouvons l'affichage statique du site www.

### Présentation b2b.mes-1.ephec-ti.be.conf
```
// Configuration du port 80 avec redirection automatique vers le https
<VirtualHost *:80>
	ServerAdmin he201779@students.ephec.be
	ServerName b2b.mes-b1.ephec-ti.be
	Redirect permanent / https://b2b.mes-b1.ephec-ti.be
</VirtualHost>

// Configuration du port 443 avec utilisation de l'https et donc du certificat ssl
<VirtualHost *:443>
	ServerAdmin he201779@students.ephec.be
	ServerName b2b.mes-b1.ephec-ti.be
	DocumentRoot /var/www/b2b.mes-b1.ephec-ti.be/

	SSLEngine on
	SSLCertificateFile /etc/ssl/certs/cert.pem
	SSLCertificateKeyFile /etc/ssl/certs/cert-key.pem
</VirtualHost>
```
Dans ce fichier, nous configurons notre site b2b : 
*  Nous déclarons dans un premier temps le VirtualHost du port 80, et donc de l'http, qui aura pour objectif de rediriger vers le port 443 et donc vers une connexion https. Nous lui attribuons également un serverName ainsi qu'un serverAdmin,
* Nous déclarons ensuite le VirtualHost du port 443, on lui attribue un serverName et nous lui donnons un fichier sur lequel baser la création du site b2b. Nous y activons également la sécurisation SSL permettant le fonctionnement du protocole HTTPS.

### Présentation www.mes-b1.ephec-ti.be.conf
// Configuration du port 80 avec redirection automatique vers le https
<VirtualHost *:80>
	ServerAdmin he201779@students.ephec.be
	ServerName www.mes-b1.ephec-ti.be
	Redirect permanent / https://www.mes-b1.ephec-ti.be
</VirtualHost>

// Configuration du port 443 avec utilisation de l'https et donc du certificat ssl
<VirtualHost *:443>
	ServerAdmin he201779@students.ephec.be
	ServerName www.mes-b1.ephec-ti.be
	DocumentRoot /var/www/www.mes-b1.ephec-ti.be/

	SSLEngine on
	SSLCertificateFile /etc/ssl/certs/cert.pem
	SSLCertificateKeyFile /etc/ssl/certs/cert-key.pem
</VirtualHost>

Dans ce fichier, nous configurons notre site b2b : 
*  Nous déclarons dans un premier temps le VirtualHost du port 80, et donc de l'http, qui aura pour objectif de rediriger vers le port 443 et donc vers une connexion https. Nous lui attribuons également un serverName ainsi qu'un serverAdmin,
* Nous déclarons ensuite le VirtualHost du port 443, on lui attribue un serverName et nous lui donnons un fichier sur lequel baser la création du site vitrine www. Nous y activons également la sécurisation SSL permettant le fonctionnement du protocole HTTPS.

### Présentation default.conf
```
<VirtualHost *:80>
	ServerAdmin he201779@students.ephec.be    
	ServerName mes-b1.ephec-ti.be     
	DocumentRoot /var/www/html/index.html           
</VirtualHost>
```

### Présentation Docker Web
```dockerfile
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
Dans ce Dockerfile, nous retrouvons les différentes étapes nécessaires à la création de l'image du service Web : 
* Nous récupérons une image de base sur laquelle l'image du container va se baser (ici PHP:7.2-Apache),
* Ensuite, nous mettons à jour les différents composants de l'image et nous installons les différents outils pour la connexion mysql,
* Nous copions les fichiers de config dans l'image à l'endroit prévu à cet effet,
* Nous créons un lien entre les deux sites activés,
* Nous créons deux répertoires dans l'image dans lesquels nous stockerons les codes sources nécessaires à la bonne création des sites,
* Nous copions les certificats SSL (que je présenterai dans le prochain paragraphe) de la machine locale vers l'image,
* Nous activons le protocole SSL,
* Enfin, nous démarrons le service afin de mettre en ligne nos deux sites.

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
Nous retrouvons ici de nouveaux les codes des sites vitrines et PHP/Mysql mais également un nouveau fichier important, le apache2.conf qui permet tout simplement de configurer le service apache.<br/>
Les fichiers restent identiques à ceux présentés précédemment mis à part le fait qu'ils soient à présent situés sur le service Web.
## Commandes pratiques pour le démarrage et la création du service
Afin de construire le container, j'utiliserai la commande `docker build -t test_web .` dans le répertoire du service. Elle permettra de récupérer le dockerfile présent dans le répertoire courant et de créer une image en se basant sur les instructions de ce dernier.<br/>
Afin de démarrer le container à présent, j'utiliserai la commande `docker run -d --name WEB -p 80:80 -p 443:443 -h mes-b1.ephec-ti.be test_web:latest` dans le répertoire courant.<br/>
Une fois les commandes ci-dessus effectuées, le service est correctement démarré et les sites sont accessibles en ligne.
_Schamroth Arthur_