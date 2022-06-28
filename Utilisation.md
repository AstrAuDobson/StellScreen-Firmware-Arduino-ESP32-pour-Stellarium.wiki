# ATTENTION - IMPORTANT
Pour un bon fonctionnement, il est nécessaire de lancer Stellarium, puis activer le hospot puis de mettre sous tension la carte ESP.
Si le WIFI n'est pas trouvé, l'écran de connexion restera figé sur la première ligne
Si Stellarium n'est pas trouvé, l'ESP rebootera jusqu'à temps d'enfin parvenir à communiquer avec Stellarium


# INITIALISATION <br>
Tout d'abord, l'écran affiche la version du firmware<br>
![](https://github.com/AstrAuDobson/StellScreen-Firmware-Arduino-ESP32-pour-Stellarium/blob/main/ecran_init1.jpg)

Puis, la connexion au WIFI et la connexion à Stellarium<br>
![](https://github.com/AstrAuDobson/StellScreen-Firmware-Arduino-ESP32-pour-Stellarium/blob/main/ecran_init2.jpg)

# ECRAN PRINCIPAL
Cet écran vous fourni le nom de l'objet sélectionné dans Stellarium, sa position AltAZ + quelques infos qui défilent en dessous<br>
![](https://github.com/AstrAuDobson/StellScreen-Firmware-Arduino-ESP32-pour-Stellarium/blob/main/ecran_principal.jpg)

# MENU PRINCIPAL
En appuyant sur la touche VALID depuis l'écran principal, vous arrivez sur le menu principal<br>
![](https://github.com/AstrAuDobson/StellScreen-Firmware-Arduino-ESP32-pour-Stellarium/blob/main/ecran_menu.jpg)

**Align With Sync :** permet d'aligner le télescope sur l'objet céleste sélectionné dans Stellarium. **ATTENTION :** l'application Synscan app windows doit être sur le menu "Align with Sync" pour recevoir correctement cette commande.<br>
**Action :** permet d'envoyer des commandes au télescope en passant par Stallarium.<br>
**FOLLOW :** mode dans lequel votre télescope suit le mouvement du centre de l'écran dans Stellarium.<br>
**Objets infos :** quelques infos sur l'objet sélectionné dans Stellarium.<br>
**Generals infos :** quelques infos sur le site d'observation réglé dans Stellarium.<br>


# MENU ACTION
**Select. object :** ouvre une liste d'étoiles et vous pouvez envoyer l'ordre à Stellarium de sélectionner une de ces étoiles (cette liste est personnalisable dans le code Arduino.<br>
**Scope to Obj :** ordonne au télescope de se rendre sur l'objet céleste sélectionné dans Stellarium.<br>
**Scope to Center :** ordonne au télescope de se rendre aux coorodonnées du centre de l'écran Stellarium.<br>
**Center selected obj. :** ordonne à Stellarium de mettre l'objet sélectionné au centre de l'écran.

# ASTUCE
Pour aligner votre télescope à distance de votre ordinateur. Après avoir suivi la procédure d'initialisation, allez à côté de votre télescope, visez l'étoile souhaité (celle-ci doit être la la list des étoiles), puis dans le menu "Select object", sélectionnez-là. Ensuite dans le mnu Principal, utilisez la fonction "Align with sync" : votre télescope est synchronisé sur cette étoile.


