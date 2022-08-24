# Présentation des schémas réseau de l'entreprise
Étant donné que j'ai réalisé ce projet seul, j'ai réalisé deux schémas réseaux de l'entreprise. 
* Le premier représente la distribution des différents services au sein de trois VPS (les adresses IP de ces derniers ne sont d'ailleurs plus valides). 
* Le second représente la distribution des services configurés au sein de mon VPS.

## Schéma réseau de tous les services dans les trois VPS
![image](https://user-images.githubusercontent.com/49406566/186283510-50f90f85-9b20-4f5e-b162-50196cf9adb6.png)
Comme nous pouvons le constater, les différents services étaient initialement censés se diviser parmi un VPS hébergeant l'intranet et deux autres hébergeant le DMZ.<br/>

### Présentation zone DMZ
La zone démilitarisée ou DMZ est la zone dans laquelle nous retrouvons les services accessibles à la fois depuis l'intérieur et l'extérieur du réseau, c'est pour cela que nous retrouvons des services primordiaux pour l'accessibilité de différentes ressources pour les visiteurs des sites comme :
* Le service DNS,
* Le service Web,
* Le service Mail,
* Ou encore le service VoIP.

### Présentation de la zone Intranet
Il s'agit de la zone la plus sécurisée du réseau, pour cause, elle contient les données les plus importantes et sensibles de l'entreprise. Nous retrouvons ainsi des services comme : 
* Le résolveur,
* L'ERP,
* Le SOA interne,
* Et évidemment, la Base de Données.

### Présentation de la zone des postes physiques
Cette zone du réseau reprend les différentes parties physiques du hangar comme : 
* Le hangar,
* La direction,
* Le secrétariat,
* L'atelier,
* Les comptas,
* Les commerciaux. <br/>

![image](https://user-images.githubusercontent.com/49406566/186283852-75fe80ff-b7bd-4293-b5a9-04f95afac41e.png)


## Schéma réseau des services intégrés dans mon VPS
![image](https://user-images.githubusercontent.com/49406566/186281611-baca2683-24d1-4f0e-9327-da576ca03a32.png)
Nous retrouvons ainsi les zones DMZ et Intranet du premier schéma dans celui-ci. Néanmoins, elles se retrouvons sur un seul et même VPS. Effectivement, le faire d'implémenter le service la mise en place de la base de données qui ne peut se situer hors de l'intranet étant une ressources très sensibles de l'entreprise.

_Schamroth Arthur_
