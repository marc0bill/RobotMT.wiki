# BUS CAN (Controller Area Network) 
<p align="center">
</p>

## Pourquoi utiliser le bus CAN?
Il existe dans le robot MT plusieurs UCEs (unité de commande électronique ), chaque UCE doit avoir la possibilité de communiquer avec les autres UCE tout en limitant les connectique. l'approche point-à-point est pratiquement impossible à cause de l'immense quantité de câblage à installer. En effet, l'installation d'un réseau de câblage pour pour un système qui possède 70 UCEs comme les voitures d'aujourd'hui va poser des problèmes de coût (en masse matériaux, maintenance) et aussi des problèmes des CEM.
On préfère employer une approche différente par le bus CAN.

## Avantages du bus CAN
### - Simplicité de fonctionnement:
 En limitant le nombre de câbles au sein du matériel, on simplifie son montage, mais également sa maintenance. Plus besoin de fouiller dans une forêt de câbles pour réparer un dysfonctionnement. De plus, c'est un système centrale qui permet de gérer les erreurs de tous les nodes connectés au bus.

### - Réduction des coûts de production:
l’installation de système Bus CAN permet la réduction de la quantité de câblage et de tous ses coûts inhérents (matériaux et main d’œuvre).

### - Robustesse:
1.  Le bus CAN permet de détecter un dysfonctionnement dans un node et l'isoler si l'erreur continue à se produire afin de ne pas perturber le fonctionnement globale du système.
2. Le bus CAN transmet et reçoit les données par une paire différentielle, ce qui permet d'assurer une grande immunité aux interférences électromagnétiques(cf. [Couche_Physique](#couche_physique)).

### - Flexibilité:
On peut facilement ajouter un node. Il suffit simplement de configurer le CAN module de ce node pour qu'il intègre le système global. Il est facile aussi de supprimer un node du système.

### - Praticité:
Chaque node a un son propre niveau de priorité définie dans son firmware.la transmission des message sur le bus se fait par l'ordre de priorité.
exempla: Deux nodes dans le systèmes commence la transmission à la même instant, la node avec le niveau de priorité haut continue sa transmission. Ensuite, la deuxième node envoie son message dés que le bus est libre de nouveau. 
 

## BUS CAN principe
Tous les messages passent dans un seul bus commun pour toutes les UCEs, et chaque UCE décide ensuite quels seront les messages à écouter et les messages à négliger (utilisation des [Filtres_Masques](#filtres_masques)).
Dans ce type de communication toutes les UCE ou nodes ont le droit à transmettre des message sur le bus. c'est pourquoi il est indispensable de mettre en place un système des priorités. En effet, la priorité d'un node à transmettre un message sur le bus est déterminé par l'identifiant de ce message (cf. [Data_Frame](#data_frame) et [Arbitrage](#arbitrage) et gestion des priorités ).

## Couche_Physique
La transmission des données est effectuée sur une paire filaire différentielle. La ligne est donc constituée de deux fils :
1. CAN L (CAN Low).
2. CAN H (CAN High).

Étant donné la nature différentielle de l'envoie des données sur le bus CAN, l'immunité électromagnétique est assurée. En effet, le montage différentiel du bus a un fort CMRR, cela permet d'éliminer le signal perturbateur (bruit) qui affecte les deux lignes CAN L et CAN H de la même manière.

<p align="center">
	<img width="609" alt="screen shot 2018-05-25 at 06 07 26" src="https://user-images.githubusercontent.com/37216758/40525698-fb62e9be-5fe1-11e8-8ce9-a109975db262.png">
</p>

## Couche_Protocole

### - Codage NRZ
Le protocole CAN impose un codage NRZ. Pendant la durée totale du bit, le niveau de tension de la ligne est maintenu, c’est à dire que pendant toute la durée durant laquelle un bit est généré. Une inconvenante de cette méthode est le risque de perte de la synchronisation des nodes lors de la transmission d'une longue suite des données identiques. Le Bit Stuffing est utilisé pour éliminer ce problème, cette technique impose au transmetteur d’ajouter  un bit de valeur opposée lorsqu’il détecte 5 bits consécutifs dans les valeurs à transmettre. L'ajout de ce bit se fait automatiquement par le gestionnaire du protocole.

### - Bit Dominant et Bit Récessif 
Le protocole CAN considère le 0 logique comme un bit dominant et le 1 logique comme un bit récessif. Le bus est en état récessif au repos, et il passe à un état récessif dés que un 0 (dominant) est transmis par un node.

### - RX/TX <=> CAN L/CAN H
le gestionnaire du protocole (MCP2515 de Microchip) transforme les les niveau logique 1 et 0 à une tension présentée sur les deux lignes du bus  CAN L/CAN H
- bit(TX/RX)= 0 <=> CANH - CANL = 2V. Dominant
- bit(TX/RX)= 1 <=> CANH - CANL = 0V. Récessif.



<p align="center">
  <img width="600" height="300" alt="screen shot 2018-05-25 at 04 56 14" src="https://user-images.githubusercontent.com/37216758/40523876-fd578ff4-5fd7-11e8-98ec-68bf19debaf3.png">
</p>

## Data_Frame



<p align="center">
	<img width="1054" alt="screen shot 2018-05-25 at 05 59 22" src="https://user-images.githubusercontent.com/37216758/40525586-37349fd8-5fe1-11e8-8c6e-3d0339361d80.png">
</p>

<p align="center">
	<img width="1236" alt="screen shot 2018-05-25 at 06 01 22" src="https://user-images.githubusercontent.com/37216758/40525608-636d60bc-5fe1-11e8-8af6-5bc373ac75fd.png">
</p>

## Arbitrage
Le problème de l'arbitrage résulte du fonctionnement multimaître. Si deux nodes ou plus tentent d'émettre un message sur un bus libre il faut régler les conflits d'accès. On effectue alors un arbitrage bit à bit (non destructif) tout au long du contenu de l'identificateur. Ce mécanisme garantit qu'il n'y aura ni perte de temps, ni perte d'informations. Dans le cas de deux identificateurs identiques, la trame de données gagne le bus. Lorsqu'un bit récessif est envoyé et qu'un bit dominant est observé sur le bus, l'unité considérée perd l'arbitrage, doit se taire et ne plus envoyer aucun bit. L'arbitrage est qualifié de CSMA/CA (Carrier Sense Multiple Access - Collision Avoidance).

### Exemple d'arbitrage sur 3 nodes 

<p align="center">
  <img width="800"  height="S00" src="https://user-images.githubusercontent.com/37216758/40525238-345ccab2-5fdf-11e8-9e2f-1b49f993cb4c.png">
</p>


## Filtres_Masques
On peut déterminer les messages reçus par un node dans son firmware en utilisant les filtres et les masques. Le node en réception va donc examiner l'identifient du message et selon sa valeur, elle décide d’écouter ou pas le message.
Le filtre sert à définir une valeur de référence de l'identifient.
Le masque sert à déterminer les bits de l’identifient du message transmis qui seront comparés par rapport au filtre.
- Si le bit de masque égale à 0, le bit de l'identifient du message transmis est automatiquement accepté.
- Si le bit de masque égale à 1, le bit de l'identifient du message transmis sera comparé avec le bit du filtre correspondant, Si les deux bits sont égaux, le bit est accepté, si non, il est refusé.

### Exemple 1

On souhaite écouter seulement les messages avec l'identifient 0h00001567.
- Filtre registre = 0h00001567.
- Masque registre = 0h1FFFFFFF.

Ici tous les bits du masque sont mis à 1, donc tous les bits de l'identifient doivent être identiques aux bits du filtre afin d’être accepté.

### Exemple 2

On souhaite écouter les messages dont l'identifient a une valeur entre  0h00001560 et 0h0000156F.
- Filtre registre = 0h00001560.
- Masque registre = 0h1FFFFFF0.

### Exemple 3

On souhaite écouter les messages dont l'identifient a une valeur entre  0h00001560 et 0h00001568.
- Filtre registre = 0h00001560.
- Masque registre = 0h1FFFFFF1.

### Exemple 4

On souhaite écouter tous les messages.
- Filtre registre = 0h0.
- Masque registre = 0h0.




