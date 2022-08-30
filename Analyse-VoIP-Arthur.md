# Analyse du service VoIP
## Traduction cahier de charges et besoins techniques
Le client souhaite que les ouvriers de l'entreprise puissent communiquer entre eux au moyen d'un serveur sécurisé et que ce dernier soit accessible depuis l'extérieur de l'entreprise pour des commerciaux. <br/>
Le client désirent que l'entreprise soit joignable en VoIP depuis internet. Ces différents appels extérieur à l'entreprise doivent ainsi arriver sur le téléphone du secrétaire.<br/>
Les commerciaux doivent également disposer d'un téléphone IP afin d'atteindre l'extérieur ou l'intérieur de l'entreprise depuis leur bureau. Également, ils disposent chacun d'un smartphone utilisables lorsqu'ils sont en déplacement.
La direction peut accéder à tous les postes internes et externes de l'entreprise et seul le secrétaire peut joindre le numéro de la direction.<br/> 
Le service comptable, divisé en deux bureaux, doit quant à lui pouvoir joindre l'intérieur et l'extérieur de l'entreprise via ces bureaux. Chacun de ces deux bureaux doivent disposer d'un numéro unique afin d'être joignable depuis l'extérieur.<br/>
Les ouvriers peuvent utiliser un téléphone situé dans le hangar et dans l'atelier pour communiquer entre eux ou vers d'autres départements de l'entreprise en interne. <br/>
Le secrétaire possède un téléphone sur son ordinateur afin de lui permettre de contacter tout le monde. De plus, c'est chez lui que les appels doivent arriver.<br/>
Tous les employés de l'entreprise possèdent une boite vocale et l'entreprise est joignable via l'adresse contact@woodytoys.be.<br/>

Aisi, différents besoins techniques sont à implémenter : 
* La mise en place d'un serveur VoIP,
* Mise en place d'un protocole PBAX,
* Une configuration et connexion du SOA externe,
* Une configuration et connexion d'un réseau interne pour les communications entres différents départements,
* La mise en place d'un firewall pour sécuriser les appels venant de l'extérieur.
* L'intégration d'un plan d'adressage précis pour les postes de travail.
* La mise en place d'un PBAX pour gérer les communications via des téléphones "classiques".

## Listing et comparaison des solutions envisageables
### Présentation Asterisk
Asterisk est un logiciel PABX créé en 1999. Il s'agit de l'un des logiciels les plus réputés dans les entreprises d'aujourd'hui afin d'assurer un système de communication par téléphonie "classique". Il offre de multiples fonctionnalités pratiques comme des menus de réponses vocales, mise en attente d'appels, des appels conférences, bloquer des appels, ... <br/>
Il s'agit d'une solution complète répondant aux différentes attentes du client.

### Présentation Elastik
Créé en 2006, Elastik se base sur le service Asterisk et offre un logiciel serveur de communication mettant à disposition différentes fonctions comme des protocoles IPBX, un service d'email, de messagerie, ... Gratuit à des fins personnelles ou commerciales basiques, il permettrait également d'intégrer les différents besoins du projet.

### Présentation de FreePBX
Il s'agit d'une communauté de développeurs et de contributeurs travaillant sur le fait de rendre plus simples des systèmes de téléphonie initialement compliqué à mettre en place.<br/>
Il s'agit également d'un interface GUI open-source gérant Asterisk. <br/>
FreePBX est un composant de FreePBX Distro comprenant un service Asterisk préinstallé dessus.<br/>
FreePBX est ainsi ici basé sur l'utilisation d'Asterisk, ne représentant ainsi pas une solution complète à nos besoins.<br/>
Il s'agit également d'un interface GUI open-source gérant Asterisk. 

## Comparaison des solutions 
|  Choix   | Chiffrements| Documentation |  Prix   | Appel Vidéo |
| -------- | ----------- | ------------- | ------- | ----------- |
| Asterisk | TLS, SRTP   | Très riche    | Gratuit | Oui |
| Elastix  | TLS, SRTP   | Pauve         | Payant  | Oui |
| FreePBX  | TLS         |               | Gratuit | Oui |

Pour ce projet, nous avons décidé d'utiliser la solution proposée par Asterisk. Ce service propose toutes les solutions nécessaires pour la bonne implémentation de toutes les demandes du client et même celles plus poussées. Non seulement ce service est gratuit, mais il est également extrêmement réputé et documenté sur interne. De plus, il est totalement compatible avec Ubuntu. <br/>
Également, Asterisk est totalement apte à la mise en place d'un système PABX qui sera utilisé pour la communication via téléphonie classique de notre entreprise.
Comme dit précédemment Asterisk met a disposition la possibilité de mettre en place des systèmes de visio-conférence avec un système de mise en attente, une messagerie instantanée, le transfert d'appel, ... De plus, il s'agit d'un service très stable et totalement gratuit. <br/>

Le service VoIP devra ici être situé dans la zone DMZ, afin qu'il soit accessible depuis l'extérieur de l'entreprise.
Pour ce faire, deux ports devront continuellement rester ouverts :

* Le port 5004, pour la transmission des flux de données media,
* Le port 5060, pour la transmission transmettre les signaux de signalisation.

## Plan d'adressage
Un plan d'adressage devra être mis en place, dans le sip.conf, lors de l'intégration du service parmi les différents départements, à savoir : 
| Poste | Adresse | Type |
| ----- | ------- | ---- | 
| La direction | 100 | Fixe | 
| Le secrétariat | 200 | Softphone |
| L'atelier | 300 | Fixe |
| Les commerciaux | 400 | Fixe |
| Commercial 1, 2, 3, ... | 501, 502, 503, ... | Mobile |
| Le hangar | 500 | Fixe |
| La compta | 600 | Fixe |
| Comptable 1 | 601 | Fixe |
| Comptable 2 | 602 | Fixe |
| Les ouvriers | 700 | Fixe |

## Configuration et implémentation de Asterisk
1. Configuration du container Docker,
2. Installation de Asterisk,
3. Configuration du fichier sip.conf afin de configurer et d'activer le protocole SIP,
4. Configuration les fichiers spécifiques à Asterisk comme le features.conf, voicimail.conf, ...
5. Attribution des identifiants SIP pour chaque poste de travail de l'entreprise,
6. Accès entre les différents départements,
7. Accès depuis l'extérieur des départements.