**I) Présentation Robot MT**

Le département Microélectronique et Télécommunications de Polytech Marseille développe son propre robot de A à Z. Chaque année le projet s'améliore grâce aux élèves de 4ème année. Ce robot, de type coupe de France de robotique, peut se déplacer de façon autonome dans son environnement, déplacer des objets, et ramasser des balles (tennis ou ping-pong).

![Photo du Robot MT](https://github.com/marc0bill/RobotMT/blob/master/ressourceWikiReadme/33511471_10212664839359813_960576668475326464_n.jpg)

**A) Constitution du Robot MT**

Ce Robot est constitué de nombreux capteurs (Infrarouge, Ultrason). Il a la possibilité d'avancer, reculer et tourner. Il possède également une pince à l'avant permettant d'attraper des objets tels qu'une balle de tennis. Chacun de ces éléments est contrôlé par une Node au préalablement programmée.

**1) Fonctionnement des capteurs**

**Capteur Infrarouge IR Sharp**

![Photo de notre capteur infrarouge](https://github.com/marc0bill/RobotMT/blob/master/ressourceWikiReadme/IR_SHARP.jpg)

Celui-ci envoi un faisceau infrarouge dans une direction bien précise, avec un angle prédéfini, de cette façon il peut connaitre la distance entre l'obstacle et le capteur. 
**voici la l'explication avec un schémas**

![schémas explicatif](https://github.com/marc0bill/RobotMT/blob/master/ressourceWikiReadme/sh%C3%A9mas%20explicatif.jpg)

ce capteur peut capter une distance allant de 1 à 5.5 mètres (distance relativement élevée), en revanche il peut capter un obstacle que dans une direction précise.

**Capteur Ultrason sfr 10**

![Image de l'ultrason utilisé](https://github.com/marc0bill/RobotMT/blob/master/ressourceWikiReadme/ultrasons-srf10.jpg)

Cet ultrason marche comme le système des chauves-souris, il envoie un ultrason et mesure le temps pour avoir le retour de celui-ci. Puis grâce à ce retard et la vitesse de cet ultrason on peut déterminer la distance entre le capteur et l'obstacle. 
**Voici un schéma explicatif**

![Schéma explicatif Ultrason](https://github.com/marc0bill/RobotMT/blob/master/ressourceWikiReadme/Sch%C3%A9mas%20explicatif%20ultrason.jpg)

ce capteur n'est capable que de capter des distances très courtes jusqu'à 5 cm (ce qui est complémentaire avec l'infrarouge). En revanche celui-ci à une directivité moins restreinte, en effet il peut capter des obstacles se trouvant presque à + ou - 90 degrés autour de lui.

**2) Fonctionnement de la batterie**
