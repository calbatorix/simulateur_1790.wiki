# Présentation du projet

Le SDIS 77 développe depuis quelques années (2003) une politique d’utilisation de moyens héliportés dans le cadre de ses missions péri-opérationnelles et opérationnelles.
Ces missions aussi variées, que la reconnaissance aérienne, la recherche de personnes, la projection de spécialistes (GRIMP, plongeurs, équipes cynophiles…) ou le transport sanitaire héliporté (TSH) impliquent l’ensemble des personnels opérationnels du SDIS 77.
La nécessité de réaliser des formations initiales et continues est primordiale au regard de ces missions. 
L’utilisation des hélicoptères opérationnels à des fins de formation est rendu difficile, car ces derniers sont utilisés de plus en plus pour les missions de secours. La réalisation d’un simulateur sur la base d’une cellule d’hélicoptère pourra répondre aux exigences de formation, de disponibilités et de variété des scénarii de missions. De la formation à la navigation destinée aux officiers, à la sensibilisation aux règles de sécurité aux abords des aéronefs impliquant chaque sapeur-pompier en passant par la para médicalisation à bord d’un hélicoptère impliquant le personnel de santé, la simulation est aujourd’hui un outil incontournable en matière de formation.

Les objectifs de ce projet sont multiples :
* Formation des officiers sapeurs-pompiers à la navigation aérienne en les mettant en situation ;
* Familiarisation des personnels avec l’environnement physique d’un hélicoptère ;
* Entrainement à la réalisation des missions (reconnaissances, évaluations…).

# Cahier des charges

Le projet, dans sa globalité, consiste à équiper une cellule réelle d’Alouette 3 (n°1790) appareil monoturbine mythique, de façon à permettre :

* L’envoi des informations des commandes de vol réelles du poste de pilotage vers un logiciel de simulation ;
* La diffusion des paramètres de vol des instruments vers la planche de bord du poste de pilotage via une interface numérique ;
* La projection des images de l’environnement externe de la cellule délivrées par le logiciel de simulation de vol sur un écran ;
* La reproduction de l’ambiance sonore intérieure de l’hélicoptère ;
* La communication interne (réseau Intercom) et externe (réseau radio).

La réalisation complète du simulateur est programmée sur 3 ans (durée de la mise à disposition de la cellule d’hélicoptère dans les locaux du lycée).
Cette première phase du projet (session 2016 du BTS SN-IR) concerne l’instrumentation des commandes de vol de la cellule, la reproduction d’instruments du tableau de bord et l’interfaçage de l’ensemble avec le progiciel de simulation X Plane.

Le travail à réaliser pour cette phase 1 est scindé en trois équipes :
* le projet 1790-1 (3 ou 4 étudiants) est relatif aux commandes de vol, actuateurs du progiciel de simulation ;
* le projet 1790-2 (4 étudiants) concerne les instruments du tableau de bord pilotés par les données
temps-réel fournies par le simulateur de vol ;
* le projet 1790-3 (4 étudiants) étend le précédent par le développement d’un module d’E/S permettant d’interfacer divers éléments de la cellule réelle (témoins lumineux, interrupteurs, potentiomètres…) avec le simulateur.

## Cahier des Charges 1790-1
La cellule fournie par le client dispose des commandes de vol traditionnelles d’un aéronef à voilure tournante : 
* levier de commande du pas collectif du rotor principal – Altitude TZ ;
* manche cyclique (inclinaison longitudinale et latérale du rotor principal) – Roll RX et Pitch RY ;
* palonnier de contrôle du pas du rotor arrière – Yaw RZ.

Ces quatre axes de contrôle du vol sont matérialisés mécaniquement par des bielles de renvoi jusqu’au combinateur, bielles situées sous le plancher de l’appareil. Les commandes de vol ont des débattements angulaires relativement faibles et il semble difficile, de part la mécanique d’origine, de placer des capteurs directement sur leurs axes respectifs ; par contre, les bielles transforment ces degrés de rotation en mouvement de translation avec une légère amplification…

Il est donc envisagé de placer des capteurs de déplacement liés aux bielles ; ces capteurs peuvent par exemple être de type potentiomètre à câble. Ces types de capteurs, en version industrielle, ont cependant un coût élevé (exemples : wireSENSOR ref. MK30 analogique, LME-France ref. LX-PA, Scaime ref. SM1).
La mise en place des capteurs sur la cellule sera assurée par l’équipe enseignante.
Le simulateur de vol retenu est X Plane version 10 ou supérieure. Ce progiciel professionnel est conçu pour recevoir les informations de contrôle d’attitude des aéronefs via une manette de jeu multi-axes.
L’enjeu du projet 1790-1 est donc de concevoir un « joystick » capable de récupérer les positions angulaires des commandes de vol de l’Alouette III et de se comporter comme un périphérique standard USB/HID.
Pour cette phase 1 de l’étude, chaque capteur pourra être prototypé par un simple potentiomètre rotatif linéaire couplé à un tambour lui-même entrainé en rotation au moyen d’un câble fixé sur la bielle. Le système embarqué « joystick » sera constitué d’un module Arduino Uno.
Une analyse chiffrée doit être effectuée pour chacun des quatre axes : de la position angulaire absolue des commandes jusqu’aux angles de pas des pales principales et secondaires. Cette étude servira à termes à la mise en place d’un instrument spécifique aux hélicoptères : l’indicateur/calculateur de pas (hors phase 1).
Le système développé doit favoriser un réglage aisé des capteurs (valeurs extrêmes, point de repos …) ; le client prévoit en effet d’hors et déjà une évolution du produit vers une cellule d’hélicoptère plus moderne (type EC145).
La structure du « joystick » doit aussi permettre d’évoluer dans le futur vers un nombre d’axes plus important, par exemple pour intégrer d’autres commandes telles que le débit (commande lié à la turbine) ; et vers la prise en charge de boutons, par exemple pour prendre en charge ceux situés sur les manettes du manche cyclique et du collectif.

## Cahier des Charges 1790-2

Le pupitre d’origine a une largeur utile d’environ 410 mm, une hauteur de 230 mm pour les deux premières rangées (emplacements 1 à 8) et une hauteur de 40 mm pour la troisième rangée. Un masque en tôle sert à la fixation des instruments (trous de diamètre 80 mm).
La solution retenue, en accord avec le client, consiste à remplacer ces instruments par une représentation virtuelle dynamique sur un écran standard ; écran sur lequel sera placé un masque à trous afin de reproduire au mieux le tableau de bord d’origine ; les coins supérieurs arrondis interdisent en effet la mise en place d’une dalle graphique à l’intérieur du pupitre.
La réalisation et mise en place du masque seront assurées par l’équipe enseignante.
Le simulateur de vol retenu est X Plane version 10 ou supérieure. Ce progiciel professionnel est capable de fournir périodiquement, sous forme de datagrammes UDP/IP (X Plane Datarefs), toutes les informations nécessaires à l’animation des instruments de vol.
L’objectif du projet 1790-2 est donc de développer une application dédiée (C++/Qt) assurant le dessin et l’animation d’instruments sans réglages (VSI + AH + DG + TC) à partir des données temps-réel fournies par le progiciel X Plane.
L’application doit être conçue de manière à accepter facilement l’intégration d’autres instruments ; les dimensions, le positionnement (relatif et/ou absolu) sur la dalle écran et les Datarefs associés de chaque instrument doivent être paramétrables (par exemple par fichier de configuration type CSV).

## Cahier des Charges 1790-3

Le projet 1790-3 est complémentaire du projet 1790-2.
Son premier objectif est de permettre la remise en service de divers éléments des tableaux de bord tels que les voyants d’alarme ou autres interrupteurs. La liste de ces éléments inclut les organes de réglage des instruments de vol.
La solution retenue consiste à réaliser un module embarque de gestion d’E/S, sur base Arduino, se comportant comme un esclave Modbus/IP. Ce module sera ainsi aisément duplicable pour augmenter le nombre d’éléments des tableaux de bord pris en charge.
Le module esclave doit, pour ce premier exemplaire, permettre au minimum de gérer 2 entrées analogiques (réglages d’instruments) et 12 E/S TOR (emplacements 9,10 et 12).
Le deuxième objectif du projet 1790-3 est de compléter ≪ the standard six ≫ par le développement des instruments réglables ALT (réglage QNH) et ASI (réglage TAS).