Ce Wiki s'adresse directement a tout les futurs utilisateurs de la programmation du bus eCAN. Ce tutoriel permet ainsi d'ajouter des messages provenant d'une node N quelconque et de lui attribuer une adresse souhaitée dans la carte mere (node 1). En complement avec la datasheet du Pic18F2331, ce tutoriel vous permettra de mieux commencer votre projet sur le Bus eCAN. Bonne lecture.

# Partie CAN (Controller Area Network)

## Comment filtrer les messages que l'on veut écouter de ceux que l'on ne souhaite pas écouter ?

Tous les messages passent dans un seul bus commun pour toutes les UCEs, et chaque UCE décide ensuite quels seront les messages à écouter et les messages à négliger.

Dans la partie ECAN1DRV.c puis se déplacer dans la fonction Ecan1RxFiltersConfig et modifier la ligne concernant C1FEN1

![capture d ecran 2018-05-25 a 21 11 47](https://user-images.githubusercontent.com/37216602/40564416-e7761002-6068-11e8-9dac-6598dbca2901.jpg)

Pour sélectionner les messages que l'on veut écouter, il suffit de savoir quel filtre on veut activer. Dans notre cas, on a activé les filtres 0,4 et 8 (d'ou le 0x111)

![capture d ecran 2018-05-25 a 22 32 01](https://user-images.githubusercontent.com/37216602/40565120-914f95ec-606b-11e8-8b1c-dccac8deccdf.png)

## Comment sélectionner l'adresse ou l'on souhaite recevoir le message dans la carte mere?

Pour sélectionner l'adresse ou l'on souhaite recevoir le message dans la carte mere il faut se déplacer dans la partie node.h

![capture d ecran 2018-05-25 a 21 11 18](https://user-images.githubusercontent.com/37216602/40565848-6f3679be-606e-11e8-9395-26d86a623881.png)

Dans cette partie, il faut définir un "SIDn" et "EIDn" dans la node ou l'on souhaite écouter (node 1 dans notre cas) et lui attribuer une adresse locale. 
Dans la node depuis laquelle on souhaite envoyer un message vers la node 1 (nodeIR dans notre cas), il est nécessaire d'écrire "TXSIDn" et le "TXEIDn" avec la meme adresse que celle dans la node 1.
Attention: Il est nécessaire de changer le "#define Noden" tout en haut du programme node.h afin de lancer le programme dans la node qui écoute puis également dans la node qui envoie le message.

## Comment changer le contenu du message que l'on souhaite envoyer vers la carte mere? 

Pour changer le contenu du message que l'on souhaite vers la carte mere, rien de plus simple. Dirigez vous dans la partie main.c et plus précisément dans le "ifdef Noden" avec n le numero de la node d'ou provient le message. Puis il suffit de modifier les valeurs de data[0],data[1],data[2],data[3]. Les valeurs prises par ces derniers peuvent être des constantes ou des variables resultant d'un capteur quelconque (pour avoir une information sur la distance avant un obstacle ou sur la temperature environnante du robot par exemple)

![capture d ecran 2018-05-25 a 23 20 51](https://user-images.githubusercontent.com/37216602/40566748-6d6a5ea8-6072-11e8-95b1-93bc94d5705f.png)

## Comment ajouter et envoyer un message provenant d'une nouvelle node vers une unite mere (exemple sur une node 3)?

1)Pour ajouter et envoyer un message d'une nouvelle node, il faut attribuer l'adresse ou l'on va envoyer le message dans l'unite mere dans node.h comme ceci:

![capture d ecran 2018-05-26 a 00 00 29](https://user-images.githubusercontent.com/37216602/40568099-cb870008-6078-11e8-9090-290c4db8d147.png)

On a ajouté ainsi SID3 avec l'adresse locale 0x81 et EID3 avec l'adresse locale 0x1C490

2) Maintenant il faut créer node3 dans node.h :

![capture d ecran 2018-05-26 a 00 00 23](https://user-images.githubusercontent.com/37216602/40568205-838645ba-6079-11e8-8b55-22a91b953978.png)

Attention a bien mettre TXSID3 et TXEID3 aux memes adresses respectives de SID3 et EID3 **dans node1**

![capture d ecran 2018-05-25 a 23 52 23](https://user-images.githubusercontent.com/37216602/40567697-bc425aea-6076-11e8-82e0-745f1a97b4ce.png)

3) Puis on recopie le code suivant et on choisit le contenu du message comme expliqué précédemment 


![capture d ecran 2018-05-26 a 00 16 50](https://user-images.githubusercontent.com/37216602/40568329-43538a56-607a-11e8-8790-b7ea35efb5ec.png)

4) Enfin on paramètre les filtres et on autorise les filtres en question en allant dans Ecan1drv.c fonction ECAN1RxFiltersConfig

On ajoute d'abord un CiRXFnSID et C1RXFnEID (avec n entre 1 et 15) pour la node 3 (8 dans notre cas) comme dans le style des autres nodes qui parlent. Ces deux lignes de codes permettent de parametrer les Registres d'identification standard du filtre d'acceptation 

![capture d ecran 2018-05-26 a 00 36 11](https://user-images.githubusercontent.com/37216602/40568769-dd87b8ca-607c-11e8-922a-9adf2e05aea2.png)

Puis on paramètre le registre de selection du masque pour le filtre n (8 dans notre cas) et on lui attribue le mask 0 (car c'est le seul qui est deja paramétré dans le code quelques lignes au dessus) :
 C1FMSKSEL2bits.F8MSK = 0x0;

Toujours pour le filtre n(8 dans notre cas) il faut configurer le RXbuffer qui recevra le filtre (on choisira le RXbuffer1 => 0x1):
C1BUFPNT3bits.F8BP = 0x1;

Enfin, comme vu précédemment, il ne faut pas oublier les filtres que l'on veut activer. On souhaite activer les filtres 0,4 et 8 donc on a:
C1FEN1 = 0x111;

Voici le code final après ajout de ces lignes de code:

![capture d ecran 2018-05-25 a 23 57 45](https://user-images.githubusercontent.com/37216602/40567856-83f543c2-6077-11e8-84bb-a17ae0befa3f.png)

Voici un exemple d'affichage des messages sur la carte mere (envoie avec eCAN puis UART):

![33663044_1942924969075780_9003994783936413696_n](https://user-images.githubusercontent.com/37216602/40569704-2b925c58-6084-11e8-8a64-56c5a3ecf920.png)
Description:
![capture d ecran 2018-05-26 a 01 53 15](https://user-images.githubusercontent.com/37216602/40570110-b505e092-6087-11e8-91a2-fe648af54c36.png)

Comme on peut observer sur ce code, nous affichons le message sur 7 Bytes:

1. Un décalage du TXSID propre a chaque message provenant des nodes qui constitue l'identifiant du message (583. pour une node comprenant un capteur d'ultrason, 519. pour notre node 3 qui affiche une constante 3 et 579. pour une node comprenant un capteur infrarouge)
2. Un décalage du TXEID propre a chaque message provenant des nodes (nous avons decide de garder le meme) 
3. La data qui comporte le contenue du message ( 583. envoie une distance en cm. 519. envoie 3 et 579. envoie une distance en mm)


Note: Les priorités des messages sont automatiquement gérées (notion d'arbitrage). Je vous invite a lire la partie Bus eCAN pour avoir plus d'information dessus.


# Partie UART
## Comment choisir le baud rate des messages a envoyer en UART?

Pour augmenter le baud rate des messages a envoyer en UART, il faut aller dans la partie main.c, int main(void)
et modifier initUART1(57600)

![capture d ecran 2018-05-26 a 01 42 13](https://user-images.githubusercontent.com/37216602/40570170-5a2facd8-6088-11e8-91b8-dc3718ded817.png)

## Comment augmenter le nombre de mot par message en UART?

La modification se fait en uart.h. Il faut faire attention de bien définir la taille des mots du stringTX qu'on peut envoyer en UART. En effet, si le message que l'on veut envoyer en UART n'est pas complet a l'affichage alors la taille des mots du stringTX n'est pas suffisante

![capture d ecran 2018-05-26 a 01 42 29](https://user-images.githubusercontent.com/37216602/40570182-7a557d94-6088-11e8-96da-930ba3bb2792.png)
