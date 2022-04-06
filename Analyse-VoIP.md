# Besoins techniques

Le service VoIP a une place importante dans l'entreprise. Cela permetterais aux différents départements de communiquer entre eux rapidement, et aussi a certains département de communiquer en direct avec l'exterieur. Nous avons donc, selon le cahier des charges, plusieurs services a mettre en place.

Le premier est de permettre le service VoIP d'etre accessible depuis Internet, l'adresse de contact sera [contact@woodytoys.be](mailto:contact@woodytoys.be), et les appels venant de l'exterieurs devront se diriger vers le poste de la secrétaire.

Le second est d'assurer la communications entre les différents sécteurs selon cette organisation:
* Les ouvriers disposent de 2 postes VoIP, un dans leur atelier et le second dans le hangar, et ils peuvent joindre les autres départements interne.
* La secrétaire est capable de contacter n'importe qui via un soft phone sur son ordinateur.
* Le service comptable est divisé en 2 bureaux. Ce département dispose d'un numéro unique qui redirigera les appels vers le premier comptable disponnible. Ce département possède également un numéro spécifique par bureau. Ils sont capables de communiquer à l'extérieur et avec n'importe qui en interne, excepté le directeur.
* Le département des commerciaux se trouve dans 1 seul et même bureau. Ils disposent de smartphones afin de pouvoir communiquer lors de leur déplacement les département interne ainsi que de joindre des personnes externes à l'entreprise. Ils peuvent communiquer avec n'importe qui excepté le directeur.
* Le directeur possède un numéro pouvant joindre l'extérieur et tout le monde en interne. Cependant, son numéro ne peut être accesible que si les appels sont en fait des appels qui ont été redirigé par la secrétaire.

Dernièrement, les employées ont accès une boite vocale personnelle.

Chose importante, Woodytoys est sur le point de racheter une entreprise concurrente, il faut donc reflechir au fait que les 2 réseaux téléphoniques soient accessibles tout en minimisant les différents changements.

Il faut également prévoir un système de visio-conférence et un système de passerelle SIP vers la téléphonie classique. 

Nous utiliserons pour ce cas un serveur IPBX qui se chargera de traduire les numéros grace a leurs annuaire de tout les téléphone / utilisateur ainsi que leurs adresse SIP correspondantes.


# Identification et comparaison des solutions possibles
## VoIP
Nous allons utiliser un protocole VoIP (Voice over Internet Protocole), qui permet la transmissions de voix sur les reseaux compatibles IP. Cela fonctionne via Internet mais aussi via les réseaux internes (LAN). L'avantage d'utiliser cela a la place de la téléphonie classique, viens du fait qu'il existe des solutions gratuite, pour des appels a l'international via internet notamment, le cout de maintenance /  mise en place est faible par rapport a la téléphonie classique, mais cependant il ne peut etre utilisé sans connexion.

Pour notre client, le choix du VoIP possède plusieurs avantages par rapport a la téléphonie classique.

## Les solutions VoIP disponible : 

Voici les différentes technologies trouvées après quelques recherches : 


Sauce : 
[Aperçu des logiciels de téléphonie Open Source](https://sip.goffinet.org/voip/telephonie-logiciels-open-source/)

[Comparison of VoIP software](https://en.wikipedia.org/wiki/Comparison_of_VoIP_software)

[Wikipedia Asterisk (PBX)](https://en.wikipedia.org/wiki/Asterisk_(PBX))