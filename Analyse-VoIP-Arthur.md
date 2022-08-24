# Analyse du service VoIP
## Traduction cahier de charges et besoins techniques
Le client souhaite que les ouvriers de l'entreprise puissent communiquer entre eux au moyen d'un serveur sécurisé et que ce dernier soit accessible depuis l'extérieur de l'entreprise par des commerciaux. La direction peut accéder à tous les postes internes et externes de l'entreprise et seul le secrétaire peut joindre le numéro de la direction. Le service comptable doit quant à lui pouvoir joindre l'intérieur et l'extérieur de l'entreprise via leur bureau.<br/>
Aisi, différents besoins techniques sont à implémenter : 
* La mise en place d'un serveur VoIP,
* Une configuration et connexion du SOA externe,
* Une configuration et connexion du réseau interne,
* La mise en place d'un firewall.
* L'intégration d'un plan de numérotation précis pour les postes de travail.

## Listing et comparaison des solutions envisageables
|  Choix   | Chiffrements| Documentation |  Prix   |
| -------- | ----------- | ------------- | ------- |
| Asterisk | TLS, SRTP   | Très riche    | Gratuit |
| Elastix  | TLS, SRTP   | Pauve         | Payant  |
| FreePBX  | TLS         |               | Gratuit |

Pour ce projet, nous avons décidé d'utiliser la solution proposée par Asterisk. Ce service propose toutes les solutions nécessaires pour la bonne implémentation de toutes les demandes du client et même celles plus poussées. Non seulement ce service est gratuit, mais il est également extrêmement réputé et documenté sur interne. De plus, il est totalement compatible avec Ubuntu. <br/>
Comme dit précédemment Asterisk met a disposition la possibilité de mettre en place des systèmes de visio-conférence avec un système de mise en attente, une messagerie instantanée, le transfert d'appel, ... <br/>

## Plan d'adressage
Un plan d'adressage devra être mis en place, dans le sip.conf, lors de l'intégration du service parmi les différents départements, à savoir : 
* La direction,
* Le secrétariat,
* L'atelier,
* Les commerciaux,
* Le hangar,
* L'accueil,
* La compta.

## Configuration et implémentation de Asterisk
1. Configuration du container Docker,
2. Installation de Asterisk,
3. Configuration des fichiers liés à Asterisk (sip.conf, extensions.conf, ...),
4. Accès entre les différents départements,
5. Accès depuis l'extérieur des départements.