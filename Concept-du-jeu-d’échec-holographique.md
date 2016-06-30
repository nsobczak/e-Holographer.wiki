Pour mettre en avant les possibilités offertes par le e-Holographer, nous avons développé un jeu d'échec holographique. 

Il s’agit d’un jeu d’échec connecté à la plateforme d’interconnexion des objets, [_Constellation_](http://www.myconstellation.io/). Le jeu relie un(e) smartphone/tablette, une pyramide holographique et le serveur constellation.

Le principe est le suivant : Le (ou les joueurs) déplace ses pièces sur l’application smartphone réalisée en 2D. Les déplacements sont alors répercutés sur le jeu affiché en 3D par l’hologramme. Ce dernier est, en outre, capable de générer des animations de combat entre les pièces. Pendant une partie, une tonne d’information/de statistique est envoyée au serveur constellation.

![Logo de l'appli 2D](https://github.com/nsobczak/e-Holographer/blob/master/Echec%202D%20-%20application/e-Holographer%20-%20ChessGame%20icon.png)

## 1.	Application du jeu 2D sur smartphone/tablette

### 1.1.	Présentation

Le jeu d’échec est une application en 2D disponible sur smartphone/tablette. Le périphérique sert de télécommande, autrement dit il contrôle la projection de l’hologramme sur le e-Holographer. 

### 1.2.	Caractéristiques

Il s'agit d'une application web que nous avons porté sur Androïd en utilisant [_Cordova_](https://cordova.apache.org/). Cette application est une application open source disponible [ici](http://htmlchess.sourceforge.net/demo/example.html).

Lorsqu'un mouvement est exécuté dans l'application, un message callback est envoyé au e-Holographer qui met alors à jour son plateau holographique en 3D.



## 2.	Package jeu 3D sur hologramme

### 2.1.	Présentation
Pour réaliser notre jeu d'échec holographique nous récupérons un modèle 3D open source réalisé avec le logiciel [_Blender_](https://www.blender.org/). Ce modèle est disponible [ici](http://chessforeva.blogspot.fr/2011/01/blender-game-engine-chess.html).

### 2.2.	Caractéristiques du package
Nous avons réalisé notre package en python. Notre package contient des message callbacks. Un de nos message callbacks met à jour la position des pièces du plateau. Il suffit donc d'utiliser la fonction sendmessage() dans le fichier javascript de notre application 2D pour mettre à jour la position des pièces sur notre plateau holographique.

#### 2.2.1.	Caractéristique des _state object_

Nous avons créé un state object qui affiche l'état de la connexion lorsque la package est déployé sur une sentinelle et qu'il est connecté à _Constellation_.

Nous aimerions créer des _state object_ permettant d'obtenir des informations sur une partie. Il serait alors possible de dresser le profil d'un joueur et de suivre l'évolution de son niveau.

Idées de _state object_ possibles :
-	Nombre de pièces perdues pendant la partie
-	Type des pièces perdues
-	Nombre de pièces abattues/tuées
-	Types des pièces abattues/tuées
-	Durée moyenne entre les coups
-	Pièce la plus souvent déplacée

#### 2.2.2.	Image représentant l’état du plateau de jeu
A chaque instant, la pyramide projette l’état du plateau de jeu. Pour réaliser cela, elle doit fusionner les images unitaires des différentes pièces. Elle réalise cette action sous 4 angles différents (vues de face, de côté et de dos). Elle réunit ensuite ces 4 images sur une seule plus grande de façon à ce que l’écran puisse projeter les 4 angles de l’image.

![Image représentant l'état du plateau en cours de jeu](https://github.com/nsobczak/e-Holographer/blob/master/Photos/JeuDechec.jpg)

#### 2.2.3.	Déclenchement des animations
Lorsqu'un mouvement déclenche la prise d’une pièce adverse, une animation de combat est lancée avant de changer l’état du plateau de jeu, puis la fusion des images est réalisée.