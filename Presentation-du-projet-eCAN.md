Voici une présentation breve du projet eCAN. Le but de ce projet est d'établir un protocole permettant la communication entre plusieurs cartes électroniques intégrés dans un robot. On utilisera par la suite 2 types de cartes électroniques (qu'on appellera sous le nom de node) présentées ci-dessous. 

La communication entre ces nodes se fera via bus eCAN (présentée dans un autre wiki). On affichera ensuite ces données échangées par l'intermédiaire du protocole UART (Universal Asynchronous Receiver Transmitter). L'avantage du protocole UART est l'affichage clair sur un ordinateur de ces données envoyées sur un canal (avec l'aide d'un logiciel comme termite) et la simplicité d'utilisation (3 fils suffisent emission Tx, reception Rx, masse GND).
Un travail en parallèle sera réalisé sur la conception d'une interface avec Python afin d'afficher autrement nos données envoyées. 

Voici la description du premier type de carte. Dans notre projet, cette carte est surtout utilisée comme unité mere dans notre projet. On l'utilisera également pour créer un message provenant d'une troisième source (il a en effet deux connecteurs pour le bus CAN donc il permet de connecter davantage de node ensemble). 
La programmation de cette carte se fait sur un microcontroleur dsPIC33FJ128MC804.
Commme autres modules important, Il y'a un MCP2551 CAN Transceiver qui permet de réaliser l'interface entre la couche physique du bus et le contrôleur du protocole et un FT232RL qui permet de réaliser l'interface USB/UART.
Autre Modules: 
1. Module Conversion DC/DC 5V/3,3V
2. Port micro USB pour alimenter la carte (5V)
3. Bouton poussoire de Reset
4. RJ11 connecteur pour connecter le programmateur ICD3 a la carte. 

![img_3110](https://user-images.githubusercontent.com/37216602/40580763-ee76e376-6145-11e8-8c71-edf3145ff815.jpg)

Voici la description du deuxième type de carte. Dans notre projet, cette carte est connectée a un capteur (IR ou US) et les données générées par ces capteurs (information de distance) sont envoyées par eCAN. On retrouve les modules MCP2551 et le meme microcontroleur dspic. Pour l'utilisation des capteurs, un module pour la réception des données analogique des capteurs et une fiche de connexion pour le capteur us sont implantés.
Autre Modules:
1. Module Conversion DC/DC 5V/3,3V
2. Alimentation 5V
3. Bouton poussoire de Reset
4. RJ11 connecteur pour connecter le programmateur ICD3 a la carte.
5. Fiche de connexion UART
6. Un LP 2985-33DBVR régulateurs de tensions 


![interfacei2c_ecan_photo](https://user-images.githubusercontent.com/37216602/40580755-d2bfa4b0-6145-11e8-94f1-150969a3d725.png)

Enfin voici un schema general théorique et expérimental du projet que nous avons realisé. Nous avions une node1 qui représentait la carte mere et qui faisait la liaison entre l'envoie en UART et le reception en eCAN.
{source1}Une nodeIR qui envoyait en eCAN a la node1 des informations sur la distance avant un obstacle du capteur Infrarouge.
{source2}Une nodeUS qui envoyait en eCAN a la node1 des informations sur la distance avant un obstacle du capteur Ultrason. 
{source3}Une node3 (meme carte que celle de l'unite mere) qui envoye une constante 3 par eCAN+UART

![33662344_1944114488956828_7824464114389876736_n](https://user-images.githubusercontent.com/37216602/40581051-f1949644-614e-11e8-8ed1-300b4020f2b7.png)

Voici le schema théorique du montage.


![33575090_10212664842079881_4840243394573762560_n](https://user-images.githubusercontent.com/37216602/40581057-196ff280-614f-11e8-9993-84fc12f2ff5e.jpg)

Voici la photo experimental du montage avec une photo du robot en second plan. La node 1(unite mere) est celle qui est alimentée directement par port USB. L'autre node verte est la {source3}. La {source2} avec le capteur US est la node la plus en bas de la photo. Enfin, la {source1} avec le capteur IR est au milieu du montage.