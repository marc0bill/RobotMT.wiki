Ce Wiki s'adresse directement a tout les futurs utilisateurs de la programmation du bus eCAN. Ce tutoriel permet ainsi d'ajouter des messages provenant d'une node N quelconque et de lui attribuer une adresse souhaiter dans la carte mere (node 1)

# Partie CAN (Controller Area Network)

## Comment envoyer plusieurs messages avec différentes sources vers une unite mere (qu'on appelera par la suite node 1)?

Il existe dans le robot MT plusieurs UCEs (unité de commande électronique ), chaque UCE doit avoir la possibilité de communiquer avec les autres UCE tout en limitant les connectique. l'approche point-à-point est pratiquement impossible à cause de l'immense quantité de câblage à installer. En effet, l'installation d'un réseau de câblage pour pour un système qui possède 70 UCEs comme les voitures d'aujourd'hui va poser des problèmes de coût (en masse matériaux, maintenance) et aussi des problèmes des CEM.
On préfère employer une approche différente par le bus CAN.

## Comment filtrer les messages que l'on veut écouter de ceux que l'on ne souhaite pas écouter ?

## Comment sélectionner l'adresse ou l'on souhaite recevoir le message dans la carte mere?

Tous les messages passent dans un seul bus commun pour toutes les UCEs, et chaque UCE décide ensuite quels seront les messages à écouter et les messages à négliger (utilisation des [Filtres](#filtres)).
Dans ce type de communication toutes les UCE ou nodes ont le droit à transmettre des message sur le bus. c'est pourquoi il est indispensable de mettre en place un système des priorités. En effet, la priorité d'un node à transmettre un message sur le bus est déterminé par l'identifiant de ce message (cf. [Data_Frame](#data_frame) et [Arbitrage](#arbitrage) et gestion des priorités ).

## Comment changer le contenu du message que l'on souhaite envoyer vers la carte mere? 
# Partie UART
## Comment choisir le baud rate des message a envoyer en UART?
## Comment augmenter le nombre de mot par message en UART?
# Exemple avec une carte mere écoutant 3 messages de 3 sources differentes 