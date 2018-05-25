## Les batteries LiPo

Le robot MT utilise des batteries LiPo (Lithium Polymère).

Avantages du LiPo : 

Inconvénients du LiPo :

Le robot dispose de 2 batteries placées en série. Ce sont des Lynxmontion 2800mAh 11,1V 3S1P 30C.
Cela signifie que les batteries contiennent chacune 3 cellules en série. Nous avons donc un total de 6 cellules en série.

* La tension nominale d'une cellule est de 3,7V
* Tension de destruction haute d'une cellule : 4,20V
* Tension de destruction basse d'une cellule : 2,5V


## Monitorer la tension aux bornes de chaque cellule des deux batteries

Le but de ce projet est de gérer la tension fournie par les des deux batteries LiPo (Lithium Polymère) du robot. 
Nous devons faire en sorte que les cellules des batteries restent dans une plage de fonctionnement que nous nous sommes fixé allant de 3V à 4V. Pour cela nous utilisons un microcontrôleur dsPIC33F pour qu'il fasse la conversion analogique / numérique puis qu'il compare la valeur convertie à notre plage de fonctionnement. Si la valeur convertie est en dehors de la plage de fonctionnement on coupe tout le circuit sauf la partie qui alimente le dsPIC. C'est à dire que l'on continue d'alimenter le régulateur de tension LM2596 qui consommera au maximum 682mA. De plus, on prévient l'utilisateur du robot qu'il y une défaillance grâce à un signal lumineux rouge.

## Relais de protection



## Le CAN du dsPIC33F
* SAR...
* Réduire les tensions d'entrées des cellules aux entrées analogiques du microcontrôleur...
* Explication du cheminement de pensée pour protéger les entrées analogiques du dsPIC qui n'acceptent que 3,3V...


## Power Management


## Comment envoyer un signal d'alerte à l'unité mère en utilisant le bus ECAN ?