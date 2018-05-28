## Ancienne carte d'alimentation (analogique)

Pour pouvoir monitorer la tension des batteries, nous devons créer une carte d’alimentation en s’appuyant sur une carte déjà conçue. Cette carte était composée d'un relais pouvant couper l'alimentation d'une ligne 5V-3A et d'une ligne 22V servant à alimenter les moteurs des roues du robot. Vous trouverez ci-dessous le schéma électrique fait sous Eagle de cette carte d'alimentation

<img width="924" alt="capture d ecran 2018-05-28 a 19 52 23" src="https://user-images.githubusercontent.com/37216929/40625114-b5b78a56-62b0-11e8-8b61-0ea501cff83c.png">


## Nouvelle carte d'alimentation (ajout d'un traitement numérique)

La nouvelle carte doit intégrer un bouton d’arrêt d’urgence qui déconnecterait les batteries en cas de surchauffe de celles-ci ou d’une tension trop basse. De plus, une anomalie serait signalée par une DEL. Cette carte doit fournir aussi plusieurs lignes d’alimentation : 1 ou 2 lignes 5V-1A, 1 ligne 5V-2,5A, 1 ligne de 12V-5A, 1 ligne 22V et 1 ligne à tension ajustable de 6 à 16V-5A. Afin d'obtenir les valeurs demandées pour chaque ligne, nous nous sommes servis de régulateurs. Ils permettent d'abaisser ou d'augmenter la tension d'entrée qu'ils reçoivent. Pour les lignes de 5V-1A et 5V-2,5A nous avons décidé de faire 2 lignes de 5V-3A. La première alimente le dsPIC33 et la seconde un Raspberry Pi model 3. Ensuite la ligne 12V-5A alimente 3 cerveaux moteurs MX28 (12V-1,5A) du robot. Enfin, la dernière ligne va de 6,25 à 7,5V-5A et sert à alimenter 1 cerveau moteur du robot. Nous n'avons pas pu respecter le cahier des charges pour cette ligne, nous avons donc décidé de choisir le meilleur compromis, 6,25V-7,5V étant la plage de fonctionnement du cerveau moteur connecté à celle-ci. On pourra ultérieurement rajouter des composants électroniques sur cette ligne. La ligne 22V n’a pas de régulateur et sert à alimenter les moteurs des roues. 

### Placement du microcontrôleur

Le microcontrôleur est directement intégré sur la carte et est situé en amont de toutes les autres lignes. Il est séparé des autres lignes par un relais qui coupe l’alimentation de toutes les lignes en cas de problème avec les batteries. Le microcontrôleur est donc toujours alimenté même en cas de problème. 
Le fait de placer le microcontrôleur directement sur la carte d'alimentation nous expose à un risque. En effet, si le microcontrôleur ne fonctionne plus pour une quelconque raison, c'est toute la carte que nous devrons jeter ! Nous avons décidé de faire ainsi pour ne pas avoir plusieurs cartes, une carte avec le microcontrôleur reliée à une autre carte avec tous les autres composants. 

### Choix du relais

Le relais que nous avons décidé de mettre est « normalement ouvert », c’est-à-dire que lorsqu’il n’est pas alimenté il est ouvert. Nous avons fait ce choix car dans le cas d’une anomalie, le microcontrôleur coupe l’alimentation du relais ce qui coupe aussi l’alimentation de toutes les autres lignes, ce qui nous permet de ne pas consommer d’énergie pour maintenir le relais ouvert.

### Choix des bobines
Pour nos régulateurs de tension nous avons choisi des bobines sous formes de tore. Leur principal avantage c'est qu'elle contiennent les lignes de champ électromagnétique et donc nous n'avons ni besoin de créer de plan de masse dédié ni de les positionner de façon orthogonale entre elles. Ainsi nous pouvons les placer côte à côte et optimiser considérablement l'espace sur notre carte.

### Design de la carte sous Eagle

Le design de cette carte est d'abord réalisé sur le logiciel Eagle 9.0.0 avant d'être usinée. Pour réaliser cette carte sous Eagle, nous avons d'abord dû faire ce qu'on appelle le "schematic" de la carte. Ce Schematic correspond au schéma électrique de la carte. Nous avons placé tous nos composants sur le schéma et nous les avons reliés entre eux (grâce à l'icône "net") pour en faire le schéma électrique. Pour trouver les composants ou les créer, se référer à l'onglet "tutoriel Eagle". Une fois le schéma électrique fini, nous pouvons passer au design du circuit imprimé. Nous avons décidé de mettre certains composants en CMS (composant monté en surface) et certains en traversant. Pour les composants de puissance (gros condensateurs, régulateurs) nous avons opté pour le traversant. Le choix de mettre les gros condensateurs en traversant est aussi un moyen d'éviter de mettre des plans de masse sous ces condensateurs CMS. En effet sans plan de masse et avec des condensateurs puissants en CMS, les perturbations électromagnétiques auraient été trop grandes. Nous avons mis tous les autres composants en CMS. Voici notre schematic :

![33868389_1692488170800699_483101370312818688_n](https://user-images.githubusercontent.com/37216929/40626291-e87f9936-62b7-11e8-8520-ff3f2638d8e3.png)

Pour passer au design du PCB, il faut cliquer sur l'icône "generate/switch to board". Une page s'ouvre sur ce qu'on appelle "le chevelu" comme ci-dessous. 

<img width="966" alt="capture d ecran 2018-05-25 a 22 04 22" src="https://user-images.githubusercontent.com/37216929/40564104-b59bb862-6067-11e8-88d9-f83ef670e5c3.png">

 Il nous reste plus qu'à placer les composants sur le PCB et à tracer les pistes. On peut utiliser l'outils "autorouter" qui permet de placer et tracer les pistes automatiquement. Ce type de routage ne sera jamais aussi bien qu'un routage manuel, mais pour le rendre un peu mieux nous pouvons faire une chose au niveau des pistes. En effet avec l'outil "autorouter" les pistes sont toutes de la même taille alors que nous avons des pistes de puissance (grosse largeur piste) et des pistes de signal (petite largeur de pistes). Pour définir ces tailles de piste au préalable, il faut retourner sur le schematic et cliquer sur "net classes". Ici on peut définir plusieurs classes de piste pour qu'elles soient ensuite prédéfinies sur le board. Donc pour déterminer la largeur des pistes, nous devons connaitre l'intensité qui les traverse et l'épaisseur des pistes. Pour toutes les pistes nous sommes sur une épaisseur de 35um. Il faudra donc pour les pistes de signal une largeur de 0,25mm au minimum (0,3mm idéalement) et pour les pistes de puissance qui doivent faire passer 5A par exemple, une largeur d'au minimum 2,5mm. On a décidé de mettre les régulateurs en bord de carte pour pouvoir y placer des radiateurs pour dissiper la chaleur. Voici le bord avec tous les éléments placés dessus (sans les pistes).

![33815905_1692488144134035_7363482139184070656_n](https://user-images.githubusercontent.com/37216929/40626292-ebeed83e-62b7-11e8-8f87-51f228c6829f.png)