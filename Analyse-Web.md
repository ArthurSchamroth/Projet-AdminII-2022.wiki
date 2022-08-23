# Analyse Web
## Besoins techniques
Le client "WoodyToys" souhaite avoir un site web vitrine avec l'adresse "www.woodytoys.be". Il demande également un second site connecté a une base de donnée pour ces revendeur, ce site sera accessible par le nom de domaine "b2b.woodytoys.be". Pour répondre à ce besoin, nous avons besoin des éléments suivants :

* Un serveur ayant une connection à internet et accessible publiquement depuis internet,
* Un logiciel web permettant de contenir au moins 2 sites web,
* Un logiciel permettant la gestion de bases de données,
* Un logiciel permettant la gestion des api,
* Une indication sur internet pour trouver l'adresse des sites (DNS).

## Identification et comparaison des solutions disponibles
* Apache : Le logiciel libre Apache HTTP Server est un serveur HTTP créé et maintenu au sein de la fondation Apache, Appache est conçu pour prendre en charge plusieurs modules lui donnant des fonctionnalités en plus: interprétation de langage , serveur proxy, configuration de serveur.
* Nginx : NGINX Open Source ou NGINX est un logiciel libre de serveur Web ainsi qu'un proxy inverse.

## Comparatif
La plus grande différence entre Apache et nginx repose sur le design architectural. Ils se discernent par leurs moyen de traiter les connexions, des données sur le trafic et de répondre aux différentes conditions des serveurs. Appache propose une a approche basée sur les processus tandis que nginx opte plus sur une approche basée sur les évènements. Contrairement à Apache, Nginx est moins gourmand en consommation de mémoire et le fait qu'il travaille en asynchrone permet de traiter plus de requêtes à la seconde, même si Nginx n’a pas de système de configuration comme Apache donc, bien qu’il soit beaucoup plus efficace et rapide, ce dernier est moins modulable.


| Solutions | Performances                                                                                                                                                                                     | Plateformes        | Prix                                                                               | Documentation  | SSL/TLS | IPV6 | Virtual hosting |
|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|------------------------------------------------------------------------------------|----------------|---------|------|-----------------|
| Apache    | Performant, mais pas léger pour le système. Ceci est dû à cause de la configuration décentralisé avec les fichiers .htaccess qu'on peut trouver dans tous les dossiers avec des pages statiques. | Linux/Windows/Unix | Gratuit                                                                            | Ultra complète | Oui     | Oui  | Oui             |
| Nginx     | Très performant gràce à l'implémentation des porcessus travailleurs. Connu pour être un programme très leger entre autres grâce à la configuration centralisée.                                  | Linux/Unix         | Gratuit, support supplémentaire disponible de la société Nginx moyennant paiement  | Complète       | Oui     | Oui  | Oui             |


## Solution choisie
La solution pour laquelle nous avons optée sera la solution Apache.
