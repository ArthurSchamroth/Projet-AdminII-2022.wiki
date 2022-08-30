# Documentation du service DNS

## Documentation relative à la modification du service 
### Ajout d'une machine/élément et d'une zone
Afin de modifier/ajouter/supprimer une machine faisant partie du sous-domaine, il est nécessaire de modifier/supprimer ou d'ajouter des ressources records dans le fichier de zone "mes-b2.ephec-ti.be". Si nous voulons par exemple ajouter le site test.ephec-ti.be qui correspond à l'adresse IP 1.2.3.4, il faut ajouter test IN A 1.2.3.4 dans ce fichier de zone (le A correspond ici au fait qu'il s'agisse d'une adresse Ipv4).<br/>
Après avoir modifié le fichier de zone, il est important de mettre à jour le Serial, soit de l'incrémenter de un, soit de le mettre à la date du jour.

### Mise à jour du service
Si une mise à jour de Bind venait à être effectuée, il est conseillé d'effectuer une sauvegarde du dossier contenant les configurations actuelles via la commande `mv /etc/bind /etc/bind.pack`. Ensuite, nous pouvons effectuer la mise à jour via les commandes `sudo apt update && sudo apt upgrade` et `apt-get install bind9`. Il suffit à présent de relancer le service via `service bind9 restart`.<br/>
À présent, si nous devons effectuer une mise à jour globale de l'OS, deux solutions s'offrent à nous : 
* Soit, nous changerions et reconstruirions l'image dans le Dockerfile,
* Soit, nous utiliserions la commande `sudo do-release-upgrade`. 

## Troubleshooting et erreurs trouvées
Afin de vérifier la bonne configuration du service, je vous renvoie vers les commandes à utiliser dans la section [Configuration DNS](https://github.com/ArthurSchamroth/Projet-AdminII-2022/wiki/Configuration-DNS). Ces commandes permettront de vérifier que tout est correctement intégré et mis en place dans ce service. <br/>
Depuis n'importe quel PC, le service DNS devrait pouvoir être accessible pour vérifier celà, nous pouvons utiliser les commandes 
* `dig www.mes-b1.ephec-ti.be`, pour vérifier la connectivité au site www,
* `dig b2b.mes-b1.ephec-ti.be`, pour vérifier la connectivité au site b2b. <br/><br/>
Néanmoins, si la connectivité venait à ne pas fonctionner comme prévu, nous pouvons effectuer ces deux commandes en remplaçant peut préciser l'adresse du DNS, `@51.178.45.190 b2b.mes-b1.ephec-ti.be`, si cette commande renvoie une réponse, nous pouvons supposer qu'une erreur de délégation a alors eu lieu. <br/>
Également, une erreur assez simple à corriger que j'ai rencontré durant mes configuration est l'oubli de certains caractères dans des fichiers de configuration. Par exemple, il est très important de bien mettre un '.' à la fin du domaine que l'on configure dans le fichier de zone, sans cela, la configuration peut ne pas fonctionner.
``` docker
;
; BIND data file for mes-b1.ephec-ti.be. zone
;
;$ORIGIN mes-b1.ephec-ti.be.
$TTL 604800
@       IN      SOA     !!! ns.mes-b1.ephec-ti.be. !!! a.schamroth.students.ephec.be. (
                        1           ; Serial
                        604800      ; Refresh
                        86400       ; Retry
                        2419200     ; Expire
                        604800 )    ; Negative Cache TTL

@          IN      NS      ns.mes-b1.ephec-ti.be.

ns          IN      A       51.178.45.190
@           IN      A       51.178.45.190

www         IN      A       51.178.45.190
b2b         IN      A       51.178.45.190
db          IN      A       51.178.45.190
```

Néanmoins, il faut savoir que si ces commandes ne fournissent pas suffisamment d'informations lors de la rencontre d'une erreur ou d'un bug, tous les logs du services se situent dans le répertoire "/var/log/" ou peuvent être obtenue via la commande `docker logs *nom du container* (ici DNS)`. <br/>

_Schamroth Arthur_

