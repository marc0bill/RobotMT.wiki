# BUS CAN (Controller Area Network) 

## Pourquoi utiliser le bus CAN?
Il existe dans le robot MT plusieurs UCEs (unité de commande électronique ), chaque UCE doit avoir la possibilité de communiquer avec les autres UCE tout en limitant les connectique. l'approche point-à-point est pratiquement impossible à cause de l'immense quantité de câblage à installer. En effet, l'installation d'un réseau de câblage pour pour un système qui possède 70 UCEs comme les voitures d'aujourd'hui va poser des problèmes de coût (en masse matériaux, maintenance) et aussi des problèmes des CEM.
On préfère employer une approche différente par le bus CAN.

## Avantages du bus CAN
### Simplicité de fonctionnement:
 En limitant le nombre de câbles au sein du matériel, on simplifie son montage, mais également sa maintenance. Plus besoin de fouiller dans une forêt de câbles pour réparer un dysfonctionnement. De plus, c'est un système centrale qui permet de gérer les erreurs de tous les nodes connectés au bus.

### Réduction des coûts de production:
l’installation de système Bus CAN permet la réduction de la quantité de câblage et de tous ses coûts inhérents (matériaux et main d’œuvre).

### Robustesse:
1.  Le bus CAN permet de détecter un dysfonctionnement dans un node et l'isoler si l'erreur continue à se produire afin de ne pas perturber le fonctionnement globale du système.
2. Le bus CAN transmet et reçoit les données par une paire différentielle, ce qui permet d'assurer une immunité grande aux interférences électromagnétiques(cf. [Couche_Physique_de_Tranmission](#couche_physique_de_tranmission)).

### Flexibilité:
On peut facilement ajouter un node. Il suffit simplement de configurer le CAN module de ce node pour qu'il intègre le système global. Il est facile aussi de supprimer un node du système.

### Praticité:
Chaque node a un son propre niveau de priorité définie dans son firmware.la transmission des message sur le bus se fait par l'ordre de priorité.
exempla: Deux nodes dans le systèmes commence la transmission à la même instant, la node avec le niveau de priorité haut continue sa transmission. Ensuite, la deuxième node envoie son message dés que le bus est libre de nouveau. 
 

## BUS CAN principe
Tous les messages passent dans un seul bus commun pour toutes les UCEs, et chaque UCE décide ensuite quels seront les messages à écouter et les messages à négliger (utilisation des [Filtres](#filtres)).
Dans ce type de communication toutes les UCE ou nodes ont le droit à transmettre des message sur le bus. c'est pourquoi il est indispensable de mettre en place un système des priorités. En effet, la priorité d'un node à transmettre un message sur le bus est déterminé par l'identifiant de ce message (cf. [Data_Frame](#data_frame) et [Arbitrage](#arbitrage) et gestion des priorités ).

## Couche_Physique_de_Transmission
La transmission des données est effectuée sur une paire filaire différentielle. La ligne est donc constituée de deux fils :
1. CAN L (CAN Low).
2. CAN H (CAN High).
Étant donné la nature différentielle de l'envoie des données sur le bus CAN, l'immunité électromagnétique est assurée. En effet, le montage différentiel du bus a un fort CMRR, cela permet d'éliminer le signal perturbateur (bruit) qui affecte les deux lignes CAN L et CAN H de la même manière.

## Couche_Protocole

### Codage NRZ
Le protocole CAN impose un codage NRZ. Pendant la durée totale du bit, le niveau de tension de la ligne est maintenu, c’est à dire que pendant toute la durée durant laquelle un bit est généré. Une inconvenante de cette méthode est le risque de perte de la synchronisation des nodes lors de la transmission d'une longue suite des données identique.

### Bit Dominant et Bit Récessif 
Le protocole CAN considère le 0 logique comme un bit dominant et le 1 logique comme un bit récessif. Le bus est en état récessif au repos, et il passe à un état récessif dés que un 0 (dominant) est transmis par un node.

### RX/TX <=> CAN L/CAN H
le gestionnaire du protocole (MCP2515 de Microchip) transforme les les niveau logique 1 et 0 à une tension présentée sur les deux lignes du bus  CAN L/CAN H
- bit(TX/RX)= 0 <=> CANH - CANL = 2V. Dominant
- bit(TX/RX)= 1 <=> CANH - CANL = 0V. Récessif.

<img width="416" alt="screen shot 2018-05-25 at 04 56 14" src="https://user-images.githubusercontent.com/37216758/40523876-fd578ff4-5fd7-11e8-98ec-68bf19debaf3.png">


<p align="center">
  <img width="598" height="403" src="">
</p>


## Filtres
## Data_Frame
## Arbitrage