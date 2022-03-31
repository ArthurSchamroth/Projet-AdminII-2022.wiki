# Présentation besoins
L'entreprise souhaiterait fournir et intégrer différentes adresses mails :
* Une adresse mail par employé sous le format "nom.prenom@woodytoys.be",
* Ainsi que deux adresses mails génériques :
  * "contact@woodytoys.be" qui redirige directement chez le secrétaire,
  * "b2b@woodytoys.be" qui redirige vers les commerciaux.

Tous les employés devront ainsi pouvoir consulter leur courrier électronique, et en envoyer, depuis leurs postes de travail, mais également en déplacement ou à domicile. 

# Solutions techniques
Afin de mettre en place ce service mail, plusieurs éléments devront être mis en place : 
* Mise en place des serveurs IMAP (Internet Message Access Protocol), POP3 (Post Office Protocol) et SMTP (Simple Mail Transfer Protocol).
* Configurer le champ MX du serveur mail dans le SOA externe afin de rediriger les requêtes mail vers ce serveur.
* Configurer les firewall afin d'effectuer une redirection des accès aux mails vers le serveur mail.
* Configurer le SOA externe afin de laisser l'accès aux mails pour les employés en déplacement.
* Configurer les adresses mails pour les employés ainsi que les adresses génériques.

# Solutions 

Une multitude de serveurs de messagerie s'offre à nous, mais voici ceux sur lesquels notre attention s'est le plus porté, de par leur réputation, leur documentation ... : 
* Axigen : Il s'agit d'un serveur de messagerie électronique complet composé de services comme SMTP, IMAP ou POP3. Doté d'une sécurité intégrée, cela permet d'éviter bon nombre d'interruption et de perte de données.
* Citadel : Citadel est une suite de messagerie et de collaboration simple, polyvalente et puissante qui utilise une architecture basée sur des « salles », permettant un flux de travail des plus uniques. Sa facilité d’installation et son administration simple et intuitive le placent parmi les meilleures solutions de groupware disponibles et qui sont également 100% gratuites et open source.
* Postfix : Serveur de messagerie électronique, il s'agit là du serveur courriel par défaut de plusieurs services de type UNIX, ce qui en fait l'un des serveurs les plus répandus et documentés. Il permet également d'éviter la majorité des spams sans même avoir à scanner le contenu des mails. Très rapide et sécurisé.
* Surgemail : Il s'agit d'un serveur de messagerie complet avec une messagerie basée sur le web. Gestion de spam, mise en miroir du serveur (donc grande résistance face aux pannes), ... 

# Comparaison des solutions
|      | Axigen | Citadel | Postfix  | Surgemail  |
| ---- | ------ | ------- | -------- | ---------- | 
| SMTP | Oui | Oui | Oui | Oui |
| POP3 | Oui | Oui | Oui (Via le service lié Dovecot) | Oui |
| IMAP | Oui | Oui | Oui (Via le service lié Dovecot) | Oui |
| Documentation | Semble faible | Semble faible | Semble assez complète | Semble assez complète |
| Coût | Gratuit, mais vite limité | Version d'essai gratuite (limité dans le temps) | Gratuit | Gratuit mais très limité |
| IPv6 | Oui | Oui | Oui | Oui |
| Linux | Oui | Oui | Oui | Oui |

# Choix et justification
Nous n'avons pas réellement relever de défaut à Postfix et nous avons donc décider de l'utiliser pour la configuration de notre service mail.<br>
Sa principale qualité est sa popularité et sa documentation. Il s'agit sans nul doute de la documentation la plus complète que nous ayons trouvé lors de nos recherches. <br>
De plus, le fait qu'aucune limite de temps, ni de nombre d'utilisateurs, contrairement aux autres serveurs, ne nous soit imposé représente un véritable plus dans notre choix.<br> 
Possédant une administration simple, il est assez simple et rapide à configurer ainsi qu'à sécuriser.

# Configuration
* Installation et configuration de Postfix, c'est à dire le configurer en tant que serveur SMTP.
* Installation et configuration de Dovecot (lié à Postfix), c'est à dire le configurer en tant que serveur POP3 et IMAP.
* Créer les différentes adresses mails : 
    * une adresse nom.prenom@woodytoys.be par employé, 
    * une adresse pour le secrétariat contact@woodytoys.be (et rediriger les mails vers b2b@woodytoys.be
* Créer un dictionnaire associant chaque boite mail à un gestion centralisée des entités
* Configurer le serveur afin de rendre les mails consultables (de façon incrémentale) : 
    * Mailbox pour le serveur,
    * POP et IMAP pour l'entreprise,
    * POP et IMAP pour l'extérieur de l'entreprise.
* Configurer le serveur afin de pouvoir envoyer des mails (de façon incrémentale) : 
    * Depuis entreprise vers entreprise,
    * Depuis entreprise vers extérieur,
    * Depuis extérieur vers entreprises.
* Intégrer service mail pour l'IPv6
* Préciser le MX dans le SOA externe (afin de lier un nom de domaine à un serveur mail)
* Donner un port forward dans le firewall afin de rediriger les accès aux mails vers le serveur mail.

# Sources 
* https://en.wikipedia.org/wiki/Comparison_of_mail_servers
* https://cloudzy.com/5-best-mail-servers-for-linux/#5-_Citadel
* https://www.postfix.org/BASIC_CONFIGURATION_README.html
* https://en.wikipedia.org/wiki/Dovecot_(software)

_Schamroth Arthur_

   
