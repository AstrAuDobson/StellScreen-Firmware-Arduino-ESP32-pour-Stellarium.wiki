Welcome to the StellScreen-Firmware-Arduino-ESP32-pour-Stellarium wiki!

# Matériel nécessaire : 
Une carte ESP32 type dev kit v1<br>
Un écran TFT type ST7789 240x320<br>
Deux interrupteurs <br>
Pièces 3d pour le boîtier (STL dans la liste des fichiers)<br>

# Prérequis ARDUINO IDE  : 
Vous devez installer les bibliothèques suivantes : <br>
**TFT_eSPI :** https://github.com/Bodmer/TFT_eSPI  <br>
**ArduinoJSON :** https://github.com/bblanchon/ArduinoJson <br>
Note : Si vous utilisez un écran ST7789, remplacez les fichiers User_Setup.h et User_Setup_Select.h dans le répertoire de la bibliothèque TFT_eSPI par ceux disponibles dans la liste des fichiers de ce projet.

# Branchements : 
DIN : D15 <br> 
CLK : D14 <br>
CS : D5<br>
DC : D27<br>
RST : D33<br>
BL : D28<br>
Btn 1 : D18<br>
Btn 2 : D19<br>
![](https://github.com/AstrAuDobson/StellScreen-Firmware-Arduino-ESP32-pour-Stellarium/blob/main/connexions.jpg)

# Configuration Stellarium:
Stellarium doit être configuré en français.<br>
Vous devez aussi avoir activé le contrôle à distance ainsi que le contrôle de télescope : <br>
Vidéo d'aide au paramétrage : https://youtu.be/591A9ptOHGk


# Configuration Ordinateur:
Pour pouvoir vous connecter en WIFI à votre télescope et permettre à la carte ESP32 de se connecter à l'ordinateur, vous pouvez ouvrir un hotspot wifi sur votre ordinateur.<br>
**ATTENTION :** l'ip à mettre dans le code arduino est bien celle du hotpsot wifi.<br>
Exemple : <br>
const char* ssid = "PC_PORTABLE"; <br>
const char* password = "123456789"; <br>
String serverName = "http://192.168.137.1:8090/"; <br> 
_8090 étant le port de communication utilisé par Stellarium_<br>









