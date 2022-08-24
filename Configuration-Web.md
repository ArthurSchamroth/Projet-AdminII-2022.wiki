# Configuration du service Web
## Commandes pratiques pour le démarrage et la création du service
Afin de construire le container, j'utiliserai la commande `docker build -t test_web .` dans le répertoire du service. Elle permettra de récupérer le dockerfile présent dans le répertoire courant et de créer une image en se basant sur les instructions de ce dernier.<br/>
Afin de démarrer le container à présent, j'utiliserai la commande `docker run -d --name WEB -p 80:80 -p 443:443 -h mes-b1.ephec-ti.be test_web:latest` dans le répertoire courant.

_Schamroth Arthur_