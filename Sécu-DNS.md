# Sécurisation du service DNS 
## Listings des risques et présentation des contre mesures mises en place
### Le DNS cache Poisoning et Spoofing
#### Présentation de l'attaque
Le principe de cette attaque se base sur le fait "d'empoisonner" le cache du service DNS en envoyant des informations erronées à ce dernier. Pour ce faire, l'attaquant doit détecter et utiliser une vulnérabilité du serveur DNS. Une fois détectée, cette faille se verra être la cible d'informations falsifiées et ce, sans contrôle d'origine. L'objectif par cet "empoisonnement" de cache est de rediriger les clients utilisant ce service DNS vers une machine pirate ou un site web malveillant.
#### Contre-mesures
La contre-mesure la plus efficace a mettre en place dans ce genre d'attaque est le DNSSec. Ce protocole va permettre de vérifier la légitimité d'une réponse DNS via un système d'authentification du DNS grâce à des clés publiques et privées. Sans ces clés, l'attaquant aura de plus grandes difficultés à attaquer et détourner le service DNS.<br/>
La seconde solution consiste en la diminution du TTL des informations stockées dans le cache du serveur, afin de limiter dans le temps la possibilité d'envoyer des informations erronées aux utilisateurs du services.

### DOS
#### Présentation de l'attaque
L'attaque DOS, ou dénis de service, consiste à envoyer un grand nombre de requêtes sans interruption vers un serveur. Une fois le serveur surchargé, ce dernier ne répondra plus correctement aux utilisateurs et le serveur deviendra ainsi inutilisable.

#### Contre-mesures
Certains habitudes peuvent être mises en place afin de limiter les dégâts en cas de non détection des ressources utilisées par des attaquants : 
* Installer un antivirus pour le réseau,
* Prévoir un serveur de secours afin de ne pas devoir arrêter totalement le service en cas d'arrêt du serveur principal suite à une attaque DOS,
* Analyser le trafic réseau pour tenter d'identifier un trafic inhabituel sur ce dernier,
* Également, l'utilisation du protocole DNSSec permet de limiter le nombre d'attaque.

## Mise en place du DNSSec
Le DNSSec permet, comme expliqué précédemment, de limiter le nombre d'attaque en renforçant l'authentification du DNS via un système de signatures basé sur la cryptographie de clés publiques.<br/>
Le but ici est de signer un fichier de zone grâce à ce système de clés asymétriques et d'utiliser ce fichier pour envoyer les nouvelles informations DNS.<br/>
Pour ce faire, voici les différentes étapes à suivre : 
1. Ajouter les lignes suivantes dans le fichier `named.conf.options` situé dans le répertoire DNS_Ext,
``` docker
allow-transfer { none; };

dnssec-enable yes;
dnssec-validation yes;
dnssec-lookaside auto;
```
Ces lignes vont permettre bloquer le transfert de zone ainsi que d'activer le service DNSSec.

2. On va ensuite créer la paire de clé permettant la cryptographie asymétrique et la signature de la zone. Pour ce faire, il faut utiliser les commandes suivantes dans le répertoire `/etc/bind/keys` : 
```
dnssec-keygen -f KSK -a RSASHA256 -b 2048 -n ZONE mes-b1.ephec-ti.be
dnssec-keygen -a RSASHA256 -b 2048 -n ZONE mes-b1.ephec-ti.be
```

3. Il est ensuite plus pratique de renommer les clés avec l'extension .ksk et .zsk via les commandes suivantes : 
```
mv /etc/bind/keys/Kmes-b1.ephec-ti.be.+008+XXXXX.key /etc/bind/keys/mes-b1.ephec-ti.be.ksk.key
mv /etc/bind/keys/Kmes-b1.ephec-ti.be.+008+XXXXX.private /etc/bind/keys/mes-b1.ephec-ti.be.ksk.private

mv /etc/bind/keys/Kmes-b1.ephec-ti.be.+008+XXXXX.key /etc/bind/keys/mes-b1.ephec-ti.be.zsk.key
mv /etc/bind/keys/Kmes-b1.ephec-ti.be.+008+XXXXX.private /etc/bind/keys/mes-b1.ephec-ti.be.zsk.private
```
Les XXXXX doivent ici être remplacés par les chiffres générés lors de la création des clés.

4. À présent, il est nécessaire signer la zone via la commande `dnssec-signzone -e20221020030000 -t -g -k ./mes-b1.ephec-ti.be.ksk.key -o mes-b1.ephec-ti.be ../mes-b1.ephec-ti.be ./mes-b1.ephec-ti.be.zsk.key`. <br/>
Si l'opération s'est correctement déroulée, on obtient une réponse identique au screen ci-dessous : 
![image](https://user-images.githubusercontent.com/49406566/186369326-e1de9960-56cd-4e7a-9eb3-e3b6efc0d332.png)

5. Il faut maintenant modifier le fichier de zone en y ajoutant le .signed 
```
zone "mes-b1.ephec-ti.be" {
    type master;
    file "/etc/bind/mes-b1.ephec-ti.be.signed";
};
```

6. Dernièrement, il est nécessaire de relancer le service Bind via la commande `service named restart`.

Pour vérifier le bon fonctionnement du DNSSec, nous pouvons utiliser un outil comme MXToolbox qui va vérifier l'authenticité et la validité du DNSSec.<br/>
![image](https://user-images.githubusercontent.com/49406566/186369656-6e52c9ba-41a0-455b-9128-1f9842f47e04.png)


_Schamroth Arthur_