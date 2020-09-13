# Comment installer
* `cd` dans le répertoire où vous souhaitez installer le serveur Blockly  
* exécuter la commande: `git clone https://github.com/AutreTechLab/cozmo-blockly.git`
* Installez les prérequis
  * `pip3 install --user cozmo [camera]`
  * `pip3 install --user tornado ws4py`
* Installez Node.js® 
  * `sudo apt install nodejs`
  * `sudo apt install npm`
  * `cd ./cozmo-blockly/nodejs`
  * `npm install`

# Lancez le server 
* `cd ./cozmo-blockly/server`
* `python3 server.py`

<br> Dirigez votre navigateur vers [`http://localhost:9090/cozmo/`](http://localhost:9090/cozmo/)