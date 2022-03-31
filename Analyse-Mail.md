# Besoins techniques issus du cahier de charges
## Présentation besoins
L'entreprise souhaiterait fournir et intégrer différentes adresses mails :
* Une adresse mail par employé sous le format "nom.prenom@woodytoys.be",
* Ainsi que deux adresses mails génériques :
  * "contact@woodytoys.be" qui redirige directement chez la secrétaire,
  * "b2@woodytoys.be" qui redirige vers les commerciaux.

Tous les employés devront ainsi pouvoir consulter leur courrier électronique, et en envoyer, depuis leurs postes de travail, mais également en déplacement ou à domicile. 

## Solutions techniques
Afin de mettre en place ce service mail, plusieurs éléments devront être mis en place : 
* Mise en place des serveurs IMAP (Internet Message Access Protocol), POP (Post Office Protocol) et SMTP (Simple Mail Transfer Protocol).
* Configurer le champ MX du serveur mail dans le SOA externe afin de rediriger les requêtes mail vers ce serveur.
* Configurer les firewall afin d'effectuer une redirection des accès aux mails vers le serveur mail.
* Configurer le SOA externe afin de laisser l'accès aux mails pour les employés en déplacement.
* Configurer les adresses mails pour les employés ainsi que les adresses génériques.
