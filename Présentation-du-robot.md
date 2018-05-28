**I) Présentation Robot MT**

Le département Microélectronique et Télécommunications de Polytech Marseille développe son propre robot de A à Z. Chaque année le projet s'améliore grâce aux élèves de 4ème année. Ce robot, de type coupe de France de robotique, peut se déplacer de façon autonome dans son environnement, déplacer des objets, et ramasser des balles (tennis ou ping-pong).

![Photo du Robot MT](https://github.com/marc0bill/RobotMT/blob/master/ressourceWikiReadme/33511471_10212664839359813_960576668475326464_n.jpg)

**A) Constitution du Robot MT**

Ce Robot est constitué de nombreux capteurs (Infrarouge, Ultrason). Il a la possibilité d'avancer, reculer et tourner. Il possède également une pince à l'avant permettant d'attraper des objets tels qu'une balle de tennis. Chacun de ces éléments est contrôlé par une Node au préalablement programmée.

**1) Fonctionnement des capteurs**

**Capteur Infrarouge IR Sharp**

![Photo de notre capteur infrarouge](https://github.com/marc0bill/RobotMT/blob/master/ressourceWikiReadme/IR_SHARP.jpg)

Celui-ci envoi un faisceau infrarouge dans une direction bien précise, avec un angle prédéfini, de cette façon il peut connaitre la distance entre l'obstacle et le capteur. 

**voici son schéma explicatif**

![schémas explicatif](https://github.com/marc0bill/RobotMT/blob/master/ressourceWikiReadme/sh%C3%A9mas%20explicatif.jpg)

Ce capteur a la possibilité de distinguer des distances allant de 1 à 5.5 mètres (distance relativement élevée), en revanche il peut capter un obstacle que dans une direction précise.

**Capteur Ultrason module OEM, MSU10**

![Image de l'ultrason utilisé](https://github.com/marc0bill/RobotMT/blob/master/ressourceWikiReadme/ultrasons-srf10.jpg)

Cet ultrason est doté de 2 cellules ultrason, le module OEM "MSU10" repose sur le principe de fonctionnement des "sonars" comme les chauves-souris. Sur sollicitation de votre microcontrôleur le modue OEM "MSU10" générera des salves d'émission sur sa cellule émettrice ultrason avant de se mettre en réception pour capter le retour de l'écho et en déduire la distance de l'obstacle. le retard entre l'émission et la réception ainsi que la vitesse de cet ultrason nous donne toutes les clefs pour déterminer la distance entre le capteur et l'obstacle. La communication entre votre microcontrôleur et le module OEM "MSU10" pourra se faire via une liaison I2C.

**Voici un schéma explicatif**

![Schéma explicatif Ultrason](https://github.com/marc0bill/RobotMT/blob/master/ressourceWikiReadme/Sch%C3%A9mas%20explicatif%20ultrason.jpg)

Ce capteur est capable de déterminer la distances (3 cm jusqu'à 6 cm max) qui le sépare d'un obstacle se présentant devant lui. En revanche celui-ci à une directivité moins restreinte, en effet son lobe horizontal de détection est de l'ordre de 72° env. Un point négatif en revanche, est que ce module ne capte que les obstacles plat (comme un mur), il ne pourra donc pas capter des petits objets. Il est donc déconseillé d'utiliser ce capteur comme capteur d'approche ou de sécurité.

**Diagramme de directivité du module OEM "MSU10"**

![](https://github.com/marc0bill/RobotMT/blob/master/ressourceWikiReadme/diagramme_directivit%C3%A9_US.PNG)

Pour conclure sur ces capteurs, On peut dire que le capteur Ultrason et l'Infrarouge sont complémentaire. En effet l'Ultrason détecte des petites distances mais avec une large directivité en revanche l'Infrarouge lui peut capter de plus grandes distances, mais avec une directivité très restreinte.

**2) Fonctionnement de la batterie**
