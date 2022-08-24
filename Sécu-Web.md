# Sécurité du service Web
## Listings des risques et présentation des contre mesures mises en place
### DOS
L'attaque DOS, ou dénis de service, consiste à envoyer un grand nombre de requêtes sans interruption vers un serveur. Une fois le serveur surchargé, ce dernier ne répondra plus correctement aux utilisateurs et le serveur deviendra ainsi inutilisable.
### Man in the middle
L'attaque de l'homme du milieu, ou man in the middle, consiste à se placer entre deux entités communicantes afin d'intercepter des données. Ces données pourront être récupérées et/ou modifiées par l'attaquant.
### Injection SQL
L'attaque par injection SQL consiste à venir injecter des requêtes SQL dans des champs non prévus à cet effet. Une fois la requête envoyée, l'attaquant obtient ainsi des informations et des retours qu'il n'est pas censé obtenir.
### Attaque XSS
Également appelée cross-site scripting, l'attaque XSS consiste à intégrer du site html ou javascript dans des failles de sécurité d'un site. Cette attaque peut être unique ou bien alors être stockée dans le script d'un site ou dans la base de données pour que cette attaque subvienne à chaque visite sur le site.

### Contre-mesures à ces différentes attaques
#### Récupération de données sensibles
Une erreur récurrente est de laisser des informations sensibles dans le repository du projet, ces informations peuvent être utilisées par des personnes malveillantes pour accéder à un service, une base de données par exemple, pour y soutirer des informations.<br/>
Dans l'exemple ci-dessous nous retrouvons une section du code PHP dans laquelle nous établissons la liaison entre le site et la base de données, pour des raisons de sécurité nous n'avons pas fourni au repository Github le nom du serveur, le mot de passe ou encore le nom de la base de données.
![image](https://user-images.githubusercontent.com/49406566/186405355-9cab9452-ab4b-4f16-bf19-e98ff8f42c8f.png)

Le fait de retirer ces informations sensibles de tous les fichiers présents dans le repository représente dores et déjà une sécurité non négligeable. 

#### Man in the middle et DOS 
Il est relativement compliqué de détecter une attaque de type DOS car il faudrait facilement savoir différencier une requête normale d'une requête envoyée par un attaquant. La mise en place de pares-feux pourraient limiter le nombre d'attaques mais elles ne seraient néanmoins pas totalement stoppées.<br/>
Nous pouvons également mettre en place un protocole de sécurisation pour se prémunir d'un attaque de l'homme du milieu, le protocole SSL et donc l'HTTPS.<br/>
Voici les différentes étapes à suivre pour l'installation d'un certificat SSL valide : 
1. Génération de la clé du CA : `openssl genrsa -aes256 -out ca.pem`,
2. Génération du certificat du CA : `openssl req -new -x509 -sha256 -days 3650 -key ca-key.pem -out ca.pem`,
3. Génération de la clé du certificat : `openssl genrsa -out cert-key.pem 4096`,
4. Génération d'une requête de signature du certificat : `openssl req -new -sha256 -subj "/CN=yourcn" -key cert-key.pem -out cert.csr`,
5. Création d'un fichier extfile contenant les alias : `echo "subjectAltName=DNS:your-dns.record,IP:257.10.10.1" >> extfile.cnf`,
6. Génération du certificat : `openssl x509 -req -sha256 -days 365 -in cert.csr -CA ca.pem -CAkey ca-key.pem -out cert.pem -extfile extfile.cnf -CAcreateserial`,
7. Liaison de confiance entre l'OS de notre machine avec le certificat : `Import-Certificate -FilePath "C:\ca.pem" -CertStoreLocation Cert:\LocalMachine\Root` via le shell de la machine locale,
8. Ajouter les lignes ci-dessous afin de lier le certificat à la page Web.: 
```docker
SSLEngine on
SSLCertificateFile /etc/ssl/certs/cert.pem
SSLCertificateKeyFile /etc/ssl/certs/cert-key.pem
```

Une fois ces dernières étapes faites, le certificat apparait dans les certificats d'utilisateurs Windows dans les "Autorités de certification racines de confiance" (ici le certificat s'appelle EPHEC).<br/>
![image](https://user-images.githubusercontent.com/49406566/186390638-a508935b-7347-477f-aef6-f6839907475b.png)

Et également, les sites devraient à présent être accessibles via le protocole https.<br/>
Le site B2B : 

![image](https://user-images.githubusercontent.com/49406566/186390842-de7330cb-0c89-4818-8746-1832697ba589.png)

Le site statique : 

![image](https://user-images.githubusercontent.com/49406566/186391239-3cb9d31b-4918-4126-beb0-5b032232a562.png)

#### Injection SQL
Une protection assurant la sécurité d'une requête SQL dans tout type de liaison à une base de données mySql est de séparer les données de la ligne de commande même. Voici une capture d'écran pour mieux illustrer la chose : 

![image](https://user-images.githubusercontent.com/49406566/186406215-f7a9ae1c-dd3d-4c15-bb3d-51695e9f42c8.png)

Ici, nous voyons plusieurs étapes sont effectuées pour assurer le bon envoi et la bonne compréhension de la requête : 
1. Vérification du formulaire, cette étape permet de vérifier que tous les champs sont correctement complétés. Ici, ils ne servent qu'à vérifier qu'une valeur a correctement été introduite dans les champs, néanmoins, il est sans aucun doute possible de pousser la vérification des champs plus loin pour s'assurer que les champs sont complétés avec une valeur valide.
2. Une fois le formulaire vérifié, on récupère les différentes données entrées dans ce dernier,
3. Une fois les données récupérées, on va préparer la requête SQL SANS fournir les données récupérées,
4. Nous allons ensuite fournir les données récupérées en tant que paramètre de la requête, en précisant le type de chacune de ces variables,
5. Enfin, nous exécutons la requête SQL complète avec ses paramètres.

Ainsi, le fait d'utiliser les données récupérées comme de simples paramètres de requête et non pas comme un élément direct de la requête permet de "conserver" leur état de données et ainsi de ne pas les utiliser comme des requêtes à part entière.

#### XSS
La manière la plus simple de se protéger d'une attaque XSS, consiste en la mise en place d'une en-tête X-XSS-Protection dans le fichier de configuration apache2.conf, afin que les deux sites jouissent directement de cette sécurité.<br/>
Pour ce faire, il suffit d'ajouter les lignes suivantes dans ce dernier : 
```
<IfModule mod_headers.c>
Header set X-XSS-Protection "1; mode=block"
</IfModule>
```
Une fois ces nouvelles lignes sauvegardées, il suffit d'effectuer un rechargement du service apache avec la commade `service apache2 reload`.<br/>
Cette solution n'est pas une solution ultime aux attaques de corss-site scripting, néanmoins, elle limite déjà le nombre de ces dernières.<nr/>

#### Fail2ban
Un outil également assez utile en ce qui concerne la sécurisation d'un serveur web et l'outil "Fail2ban". Il est très simplement installable via la commande `apt-get install fail2ban` sur le serveur web. Fail2Ban est un IPS (Intrusion Prevention System), il permet de bloquer un attaquant en se basant sur les logs du service attaqué. Il permet ainsi de se protéger contre des attaques comme : 
* Les attaques par intrusion de force (brute-force), ces attaques visent directement le serveur et Fail2ban permettent de détecter les tentatives de connexions infructueuses et bloque les adresses IP des attaquants.
* Les attaques par déni de service, Fail2ban protège ici le serveur en détectant et bloquant les adresses IP à la source de trop nombreuses requêtes d'affilées.

_Schamroth Arthur_