# Sécurité du service Web
## Listings des risques et présentation des contre mesures mises en place
### DOS
L'attaque DOS, ou dénis de service, consiste à envoyer un grand nombre de requêtes sans interruption vers un serveur. Une fois le serveur surchargé, ce dernier ne répondra plus correctement aux utilisateurs et le serveur deviendra ainsi inutilisable.
### Man in the middle
L'attaque de l'homme du milieu, ou man in the middle, consiste à se placer entre deux entités communicantes afin d'intercepter des données. Ces données pourront être récupérées et/ou modifiées par l'attaquant.
### Injection SQL
L'attaque par injection SQL consiste à venir injecter des requêtes SQL dans des champs non prévus à cet effet. Une fois la requête envoyée, l'attaquant obtient ainsi des informations et des retours qu'il n'est pas censé obtenir.

### Contre-mesures à ces différentes attaques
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


_Schamroth Arthur_