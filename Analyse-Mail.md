# Présentation besoins
L'entreprise souhaiterait fournir et intégrer différentes adresses mails :
* Une adresse mail par employé sous le format "nom.prenom@woodytoys.be",
* Ainsi que deux adresses mails génériques :
  * "contact@woodytoys.be" qui redirige directement chez la secrétaire,
  * "b2@woodytoys.be" qui redirige vers les commerciaux.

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
| POP3 | Oui | Oui | Oui | Oui |
| IMAP | Oui | Oui | Oui | Oui |
| Documentation | Semble faible | Semble faible | Semble assez complète | Semble assez complète |
| Coût | Gratuit, mais vite limité | Version d'essai gratuite (limité dans le temps) | Gratuit | Gratuit mais très limité |
| IPv6 | Oui | Oui | Oui | Oui |
| Linux | Oui | Oui | Oui | Oui |