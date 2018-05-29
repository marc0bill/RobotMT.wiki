# Les batteries LiPo

Le robot MT utilise des batteries LiPo (Lithium Polymère).

Avantages du LiPo :

-**Charge** : Comme les NiMh, on les charge à 1C, soit à l'ampérage qui correspond à leur capacité. Certaines batteries peuvent être chargées à 2C, voir plus.

-**Décharge** : Les batteries LiPo ont une forte intensité de décharge car il n y a pas d’effet de PEUKERT  qui est lié à la résistance interne de la batterie; plus on décharge fort et plus la chute de tension est importante et fait atteindre le seuil de tension minimale critique plus rapidement.

-**Le poids** : En effet, ces batteries sont démunies de tout emballage de métal qui alourdissait fortement les batteries au Nickel.

-**Entretient** : Aucun effet mémoire donc  pas d'entretiens de décharge/charge. Par contre, il faut faire attention aux chocs. Il vaut mieux prendre des packs en coque rigide plutôt que des sticks.

Inconvénients du LiPo :

- Durée de vie limitée à quelques dizaines de cycles (50 à 100). 
- Usure même si non utilisée.
- Nécessite un chargeur spécifique avec équilibrage.

Le robot dispose de 2 batteries placées en série. Ce sont des Lynxmontion 2800mAh 11,1V 3S1P 30C.
Cela signifie que les batteries contiennent chacune 3 cellules en série. Nous avons donc un total de 6 cellules en série.
![](http://blog.patrickmodelisme.com/public/images/Tuto_Lipo/xschema_3s1p.JPG.pagespeed.ic.O5HlPYiNix.webp)
* La tension nominale d'une cellule est de 3,7V
* Tension de destruction haute d'une cellule : 4,20V
* Tension de destruction basse d'une cellule : 2,5V

En dehors de cette plage de tension, on risque d’endommager les batteries. D’où l'intérêt du Monitoring des batteries.

# Monitorer la tension aux bornes de chaque cellule des deux batteries

Le but de ce projet est de gérer la tension fournie par les des deux batteries LiPo (Lithium Polymère) du robot. 
Nous devons faire en sorte que les cellules des batteries restent dans une plage de fonctionnement que nous nous sommes fixé allant de 3V à 4V. Pour cela nous utilisons un microcontrôleur dsPIC33F pour qu'il fasse la conversion analogique / numérique puis qu'il compare la valeur convertie à notre plage de fonctionnement. Si la valeur convertie est en dehors de la plage de fonctionnement on coupe tout le circuit sauf la partie qui alimente le dsPIC. C'est à dire que l'on continue d'alimenter le régulateur de tension LM2596 qui consommera au maximum 682mA. De plus, on prévient l'utilisateur du robot qu'il y une défaillance grâce à un signal lumineux rouge.

# Relais de protection
Tous les régulateurs de tension qui n'alimentent pas le dsPIC + la propulsion consomme au maximum 6,9A. Si par sécurité on prend 25% de marge en plus sur cette consommation, on trouve 8,6A. Ainsi le relais doit pouvoir fermer au minimum un courant de 9A (courant de contact). 
De plus il faut choisir la configuration des contacts du relais. Nous sommes parti sur du SPST-NO. Cela signifie Single Pole Single Throw - Normally Open. C'est la configuration la plus simple et celle qui nous convient le mieux : c'est un simple interrupteur ON/OFF qui est normalement ouvert. Nous avons choisi de le prendre normalement ouvert car lorsqu'il y a une défaillance batterie cela permet de ne pas consommer en plus dans la bobine du relais.
Enfin il faut choisir la tension d'alimentation de la bobine du relais. Ici nous avons choisi une tension d'alimentation de 5V. Nous avons donc tiré une ligne de tension depuis la sortie du régulateur de tension LM2596T qui alimente le dsPIC, controlé par un NMOS dont la grille est reliée à une sortie numérique du dsPIC.

Ainsi nous avons choisi le relais T9GV1L14-5 de chez TE CONNECTIVITY car il répond parfaitement à notre cahier des charges : 
* Courant de contact : 30A
* Tension bobine : 5V
* Puissance consommée par bobine : 900mW
* Courant consommé par la bobine : 180mA
* Configuration des contacts : SPST-NO


# Le CAN du dsPIC33F

Le Convertisseur Analogique-Numérique du dsPic33f est de type SAR (Successive Approximation Register).

Le module ADC peut fonctionner dans deux modes : 

•Mode 10-bit qui nous permet d’utiliser les 4-channel

•Mode 12-bit  qui nous permet d’utiliser un seul channel ( single-channel ADC)

## Software
=> On se place dans le mode 12-bit  qui nous permet d’utiliser un seul channel ( single-channel ADC)
La fréquence de conversion peut atteindre 1.1 Msps avec 32 entrées analogiques( AN0-AN31) dont on utilisera que 6 entrées (AN0-AN5) pour pouvoir monitorer la tension aux bornes de chaque cellule des batteries LiPo.
Pour un fonctionnement optimal, la conversion analogique numérique du module ADC du dsPIC33F a plusieurs « trigger source »  dont on configure le Timer 3 pour contrôler la conversion avec une période définit par le timer3. Pour les dispositifs sans DMA, le module ADC est connecté à un buffer de 16 bits (ADCxBUF0) où on récupère la valeur convertie.
L’acquisition de la tension fournie par les batteries (idéalement de chaque cellule des batteries) se fait sur les entrées analogiques du dsPIC33F (AN0-AN5). Mais vu que la tension maximale qui peut être acceptée par le dspic33f est de 3.3 V, il faut donc réduire cette la tension acquise. Pour cela on peut mettre en place soit un simple pont diviseur, soit un amplificateur opérationnel.   

### Multi-Conversion
Dans un premier temps, on peut faire l’acquisition de la tension fournie par les batteries sur l’entrée analogique AN0 et faire la conversion analogique-numérique d’une manière permanente. Afin de ne pas décharger les batteries, il faut penser à faire la conversion chaque intervalle de temps d’une manière régulière. Pour ceci un Timer3 a été configuré pour trigger l’ADC chaque 0.83Sec.En effet, La fréquence du fonctionnement du dsPic est de : 

Fcy = Fosc/2 =20 MHz  => Tcy = 50 ns. Le timer a été configuré avec un prescaler maximal de 256 et une valeur initiale minimale : 

![eq](https://user-images.githubusercontent.com/37216645/40586920-ed2d7d44-61c8-11e8-95df-066e265c4543.PNG)


Par exemple la conversion de la tension 2.5V, à l'adresse 0x300 qui correspond au buffer ADC1BUF0: 

![download](https://user-images.githubusercontent.com/37216645/40586678-cfb6861e-61c5-11e8-800a-0acb6267835b.jpg)

En effet, la tension full scale est de 3.3V: ![adc](https://user-images.githubusercontent.com/37216645/40586796-6b70938c-61c7-11e8-8992-9db6d4593da1.PNG)
Donc : ![exmpl](https://user-images.githubusercontent.com/37216645/40586863-2df21b4c-61c8-11e8-81c4-a651443fcbe7.PNG)

Ensuite, afin de contrôler l’équilibre de tension entre les 6 cellules et par conséquent optimiser la durée de vie, mais aussi pour des questions de sécurité, car un déséquilibre peut entraîner la surcharge d'un élément. Il y a là un vrai danger: dégazage d'hydrogène et risque d'inflammation spontané!
Donc il faut faire l’acquisition de la tension aux bords de chaque cellule des batteries. A l’aide du dspic33f en configurant un seul channel CH0, on peut convertir la tension sur AN0 jusqu’à AN5 et récupérer les valeurs à partir de l’ISR de l’ADC sous forme d’un tableau. Ceci est pour pouvoir déterminer exactement laquelle des cellules est déséquilibrée et cause l'anomalie. 

Par exemple si on met sur AN0 et AN1 des tensions de 3.3V et 1.5V respectivement on obtient les résultats suivants:
![1 v et1 46](https://user-images.githubusercontent.com/37216645/40586480-d5b90382-61c2-11e8-8b8c-eb68c02acc74.PNG)

### Power management
La contrainte imposée par l’acquisition des tensions fournie par les batteries chaque intervalle de temps est la consommation de puissance et par conséquent le déchargement des batteries. Comme solution on peut envisager des modes de fonctionnement Low Power. A l’aide d’un Watchdog Timer (WDT) on peut diminuer la fréquence de conversion et prolonger l’intervalle de temps où l’ADC est off de 0.83Sec jusqu'à 6.87Sec en configurant un prescaler de 128 et postscaler de 16.384. 

Fcy=20Mhz =>Tcy=50ns

T'/Tcy *1/128*1/16.384= 65517.42
Dans ce cas, la valeur initiale imposée sera (65517)10 = (FFED)16.

## Hardware

Les entrées analogiques du dsPIC33F acceptent une tension maximale de 3,3V. Il existe deux solutions pour relever la tension de chaque cellules des batteries : 
* Sol1 : Relever la tension entre la borne + de chaque cellule et le ground => Ponts diviseurs
* Sol2 : Relever la tension aux bornes de chaque cellule => AOP

Nous avons commencé par étudier la Sol1 car c'est celle qui est la plus simple à mettre en oeuvre. Mais il y a cependant deux paramètres à prendre en compte : 
* Param1 : La résistance interne des entrées analogiques : nous l'avons estimée à environ 2kohms et vérifiée avec la littérature.
* Param2 : L'impédance équivalente vue par les entrées analogiques : la datassent recommande 200ohms **maximum** !

**Etape1 :**
Ainsi nous avons dimensionné  6 ponts diviseurs de tension en respectant les paramètres ci-dessus.
Problème : cela consomme beaucoup trop !! Environ 64mA !!!
Il faudrait donc mettre des relais en amont de chaque pont diviseur pour limiter cette consommation mais on se rend bien compte que cette solution n'est pas idéale (volumineux, couteux, rajoute de la complexité dans le routage des pistes).

**Etape2 :**
Comme on sait que le dsPIC33F contient une résistance interne d'environ 2kohms. On pourrait réaliser le pont diviseur de tension directement avec cette résistance. Ainsi de l'extérieur on ne verrait qu'une seule résistance de tirage. On arrive alors à diminuer la consommation par 8 !! On ne consomme plus que 8mA cependant **Param2 n'est plus respecté**... Il faudrait réaliser des mesures pour voir si c'est réellement problématique.

**Etape3 :**
Utiliser le circuit de power management de chez TI (bq76PL536-Q1) fait pour le contrôle des tensions d'une batterie jusqu'à 6 cellules. Il réalise l'abaissement des tensions, la conversion analog/num, et on peut même lui raccorder un capteur de température. Il devra communiquer avec le dsPIC33F avec le protocole SPI pour pouvoir traiter les défaillances. Cela semble être une solution compacte et efficace qu'il nous reste à tester.

**Remarque :** Aller voir le fichier excel dans carte/alimentation pour voir tous les détails des calculs qui ont menés aux résultats ci-dessus.

# Communication avec unité mère
Comment envoyer un signal d'alerte à l'unité mère en utilisant le bus ECAN ?

Pour pouvoir protéger les batteries Lipo, on envoie les informations des tensions sur le bus eCAN du robot ainsi qu’un signal d’alerte d’un disfonctionnement lorsqu'il y a un déséquilibre de tension dans les batteries ou non respect de leurs plage de fonctionnement ( l'anomalie est indiquée à travers un signal lumineux).