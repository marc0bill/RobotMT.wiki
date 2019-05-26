### **********Cet article décrit les étapes nécessaires à l’installation du logiciel de la carte CAN SPI CLICK sur la carte Raspberry Pi.**********
* Téléchargez la dernière version de Raspbian Jessie et créez une image SD.
* Faites une mise à jour en premier.
1. sudo apt-get update 
2. sudo apt-get update 
3. sudo apt-get upgrade 
4. sudo reboot
* Ajouter les superpositions par:
1. `sudo nano /boot/config.txt`
* Ajoutez ces 3 lignes à la fin du fichier:
1. `dtparam=spi=on`
2. `dtoverlay=mcp2515-can0,oscillator=10000000,interrupt=06`
3. `dtoverlay=spi-bcm2835-overlay`
4. `sudo reboot`
* Vous pouvez maintenant mettre en place l'interface CAN:
1. `sudo /sbin/ip link set can0 up type can bitrate 500000`
* Téléchargez et copiez les programmes de test CAN sur le Pi.
1. `git clone https://github.com/linux-can/can-utils.git``
2. `cd can-utils`
3. `./autogen.sh`
4. `./configure`
5. `make`
6. `make install` (avec les privilèges root)
* Téléchargez maintenant les fichiers Python-CAN:
1. `https://bitbucket.org/hardbyte/python-can/get/4085cffd2519.zip`
* Décompressez et installez par:
1. `sudo python3 setup.py install`
* Téléchargez maintenant les fichiers sources Python pour notre application:
1. `git clone https://github.com/marc0bill/RobotMT/tree/Alim/python/CAN.git`
* Pour démarrer le programme de test de l'émession des données:
1. `python3 can_tx.py`
* Pour démarrer le programme de test de la reception des données:
1. `python3 can_rx.py`