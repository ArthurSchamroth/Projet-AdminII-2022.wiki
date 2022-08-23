# État de configuration du Service DNS.
## Commandes Pratiques.
### Commande de création et de démarrage du container Docker.
Une fois placé dans le répertoire DNS_Externe, les deux commandes permettent de : <br/>
1. Créer une image docker à partir du Dockerfile présent : <br/>
`docker build -t test_dns .`,
2. Démarrer cette image dans un container Docker : <br/>
`docker run -d --name DNS -p 53:53/udp test_dns:latest`.

### Commande de vérification de la configuration.
Une fois placé dans le répertoire /etc/bind dans le shell du container, nous pouvons tester la configuration de notre DNS via ces deux commandes : 
* `named-checkconf`, qui ne retourne rien si le service est correctement configuré.
* `named-checkzone mes-b1.ephec-ti.be. mes-b1.ephec-ti.be`; qui retournera le numéro serial du fichier ainsi qu'un OK si le fichier de zone est correctement intégré.

### Vérification de la connectivité
Depuis n'importe quel PC, le service DNS devrait pouvoir être accessible pour vérifier celà, nous pouvons utiliser les commandes 
* `dig www.mes-b1.ephec-ti.be`, pour vérifier la connectivité au site www,
* `dig b2b.mes-b1.ephec-ti.be`, pour vérifier la connectivité au site b2b.

## Délégation du DNS
Afin de rendre notre DNS accessible par tous, il faut que la zone "ephec-ti.be" possède nos Ressources Records. Pour ce faire, il faut envoyer ces dernières la personne responsable du fichier de zone (ici Madame Van Den Schrieck). 
```
mes-b1.ephec-ti.be.          IN NS                          ns.mes-b1.ephec-ti.be.
ns.mes-b1.ephec-ti.be.       IN A                           51.178.45.190 ; 
```

_Schamroth Arthur_
