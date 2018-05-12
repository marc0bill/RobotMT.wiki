# BUS CAN (Controller Area Network) 

## Pourquoi utiliser le bus CAN?
Il existe dans le robot MT plusieurs UCEs (unité de commande électronique ), chaque UCE doit avoir la possibilité de communiquer avec les autres UCE tout en limitant les connectique. l'approche point-à-point est pratiquement impossible à cause de l'immense quantité de câblage à installer. En effet, l'installation d'un réseau de câblage pour pour un système qui possède 70 UCEs comme les voitures d'aujourd'hui va poser des problèmes de coût (en masse matériaux, maintenance) et aussi des problèmes des CEM.
On préfère employer une approche différente par le bus CAN.

## Avantages du bus CAN
### Dimplicité de fonctionnement:
 En limitant le nombre de câbles au sein du matériel, on simplifie son montage, mais également sa maintenance. Plus besoin de fouiller dans une forêt de câbles pour réparer un dysfonctionnement. De plus, c'est un système centrale qui permet de gérer les erreurs de tous les nodes connectés au bus.

### Réduction des coûts de production:
l’installation de système Bus CAN permet la réduction de la quantité de câblage et de tous ses coûts inhérents (matériaux et main d’œuvre).

### Robustesse:
1.  Le bus CAN permet de détecter un dysfonctionnement dans un node et l'isoler si l'erreur continue à se produire afin de ne pas perturber le fonctionnement globale du système.
2. Le bus CAN transmet et reçoit les données par une paire différentielle, ce qui permet d'assurer une immunité grande aux interférences électromagnétiques(cf. [Support_Physique_de_Tranmission](#support_physique_de_tranmission)).

### Flexibilité:
On peut facilement ajouter un node. Il suffit simplement de configurer le CAN module de ce node pour qu'il intègre le système global. c'est facile aussi de supprimer un node du système.

### Praticité:
Chaque node a un microcontrôleur ou une calculette et donc on peut facilement déterminer la contribution de ce node dans le bus CAN et les données à recevoir par le bus et ensuite réagir par conséquent.
 

## BUS CAN principe
Tous les messages passent dans un seul bus commun pour toutes les UCEs, et chaque UCE décide ensuite quels seront les messages à écouter et les messages à négliger (utilisation des [Filtres](#filtres)).
Dans ce type de communication toutes les UCE ou nodes ont le droit à transmettre des message sur le bus. c'est pourquoi il est indispensable de mettre en place un système des priorités. En effet, la priorité d'un node à transmettre un message sur le bus est déterminé par l'identifiant de ce message (cf. [Data_Frame](#data_frame) et [Arbitrage](#arbitrage) et gestion des priorités ).

## Support_Physique_de_Tranmission
## Filtres
## Data_Frame
## Arbitrage