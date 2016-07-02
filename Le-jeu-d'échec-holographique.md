## Le jeu d'échec holographique

Pour mettre en avant les possibilités offertes par le e-Holographer, nous avons développé un jeu d'échec holographique. Il s’agit d’un jeu d’échec connecté à la plateforme d’interconnexion des objets, [_Constellation_](http://www.myconstellation.io/). Le jeu relie un(e) smartphone/tablette, le e-Holographer et le serveur constellation.

Vous savez maintenant contrôler l'affichage du e-Holographer. Pour réaliser notre jeu d'échec Holographique ce n'est pas beaucoup plus compliqué puisque cela repose sur de l'affichage d'image.

L'idée du jeu d'échec Holographique est d'afficher un plateau holographique en 3D représentant l'état du jeu à partir d'un jeu disponible sur smartphone/tablette. Afin d'apporter un intérêt supplémentaire à notre plateau holographique nous souhaitons afficher des animations de combat lorsqu'une pièce est prise par une autre.

### 1. L'application de contrôle (jeu d'échec 2D)
Pour réaliser notre application de contrôle nous souhaitons utiliser un jeu d'échec 2D pour smartphone/tablette. Pour cela nous choisissons d'utiliser une application web open source disponible [ici](http://htmlchess.sourceforge.net/demo/example.html). Cette application est très complète et nous n'aurons pas besoin de toutes ses fonctionnalités.
Nous voulons qu'à chaque déplacement de pièce les informations de mise à jour soient envoyées à notre package par l'intermédiaire de message callback. 

#### Le html
Afin de connecter notre application à Constellation, nous allons avoir besoin d'ajouter 3 bibliothèques dans notre code :

<pre class="lang:js decode:true " >
&lt;script type="text/javascript" src="scripts/jquery-2.1.3.min.js"&gt;&lt;/script&gt;
&lt;script type="text/javascript" src="scripts/jquery.signalR-2.2.0.min.js"&gt;&lt;/script&gt;
&lt;script type="text/javascript" src="scripts/Constellation-1.8.0.js"&gt;&lt;/script&gt;
</pre> 

Dans le body de notre html nous ajoutons une ligne pour indiquer l'état de la connexion à Constellation. Nous l'ajoutons juste après le titre.

<pre class="lang:js decode:true " >
&lt;p&gt; &lt;b&gt;Etat :&lt;/b&gt; &lt;span id="state"&gt;Non connecte&lt;/span&gt; à &lt;i&gt;constellation&lt;/i&gt; &lt;/p&gt;
</pre> 

Il faut maintenant lier cette ligne à Constellation. Nous modifions donc la partie javascript incluse dans le head de notre html.

<pre class="lang:js decode:true " >
// Constellation

constellation = $.signalR.createConstellationConsumer(
    "&lt;URI du serveur constellation&gt;", "&lt;clé d'accès au serveur Constellation&gt;", "&lt;Friendly name&gt;");	// à remplacer par les infos relatives à votre serveur Constellation
// ^ variable globale

constellation.connection.stateChanged(function (change) {
    if (change.newState === $.signalR.connectionState.connected) {
        $("#state").text("Connecte");
        constellation.server.sendMessage({ Scope: 'Package', Args: ['HolographerPythonPackage'] },
            'InfosConnection', '');
    }
    else {
        $("#state").text("Non connecte");
    }
});
</pre>

Désormais, dès que nous lancerons la connexion à constellation, cette ligne affichera "connecte à constellation". Pour lancer la connexion, nous définirons une fonction setConnectionToConstellation() dans notre javascript. Nous appellerons cette fonction dans la fonction initChess() de la partie javascript du head de notre html :

<pre class="lang:js decode:true " >
function initChess() {
    chess.setConnectionToConstellation(constellation);   //démarre la connexion à constellation
    chess.useAI(document.chessCtrl1.useAI.checked);
}
</pre> 


#### Le javascript : chess.js

La première chose que nous faisons dans le javascript est d'ajouter la fonction setConnectionToConstellation() dont nous avons parlée.

<pre class="lang:js decode:true " >
return {
    setConnectionToConstellation: function (serveurConstellation) {
        //Fonction qui initialise la connexion au serveur constellation
        console.log("setConnectionToConstellation()");
        serveurConstellation.connection.start();        
    },
    help: ...
</pre> 


#### L'application pour smartphone/tablette

Nous avons une application web qui fonctionne, mais nous souhaitons pourvoir jouer à notre jeu depuis un smatphone ou une tablette. Afin de convertir notre application, nous utilisons [_Cordova_](https://cordova.apache.org/). Nous pouvons transformer notre application web en une application Androïd, IOS, Blackberry OS... Nous choisissons Androïd.

Le logo de notre application :

![Logo de l'appli 2D](https://github.com/nsobczak/e-Holographer/blob/master/Applications/Le%20jeu%20d'%C3%A9chec%20holographique/Application%20de%20contr%C3%B4le%20-%20Echec%202D/e-Holographer%20-%20ChessGame%20icon.png)


### 2. Le jeu d'échec 3D
Pour réaliser notre plateau d'échec holographique en 3D nous choisissons d'utiliser un modèle 3D open source créé avec le logiciel Blender. Ce modèle est disponible [ici](http://chessforeva.blogspot.fr/2011/01/blender-game-engine-chess.html). Vous pouvez constater qu'il s'agit en réalité d'un jeu indépendant. Encore une fois nous n'allons pas avoir besoin de toutes ses fonctionnalités. Nous ne prenons que le modèle 3D.
Il nous faut pouvoir afficher des images du plateau mis à jour selon 4 points de vue différents. Nous avons donc créé 2 caméras supplémentaires. Afin de pouvoir afficher toutes les configurations imaginables, nous prenons des rendus de chaque pièce, sur chaque case, avec chaque caméra. Nous utiliserons ensuite des scripts python pour reconstituer le plateau en cours de jeu à partir de ces images unitaires.
Ce travail étant très fastidieux, vous pouvez retrouver toutes ces images sur notre github.

#### Les scripts python

A chaque instant, le e-Holographer projette l’état du plateau de jeu. Pour réaliser cela, notre package doit fusionner les images unitaires des différentes pièces. Il réalise cette action sous 4 angles différents (vues de face, de côtés et de dos). Il réunit ensuite ces 4 images sur une seule plus grande de façon à ce que l’écran puisse projeter les 4 angles de l’image. Nous créons donc un script python qui s'occupe de faire tout cela.

Nous créons également un script python permettant de lancer des vidéos avec le logiciel vlc en plein écran. 

Ces scripts python sont également disponibles sur notre guthub.

![Image représentant l'état du plateau en cours de jeu](https://github.com/nsobczak/e-Holographer/blob/master/Photos/JeuDechec.jpg)

#### Le package
Nous avons réalisé notre package en python. Il contient plusieurs message callbacks qui utilisent nos scripts python. Nous pouvons également ajouter des state object à notre package.

##### Les message callbacks

Le message callback principal est celui de la mise à jour du plateau. Lorsqu'un mouvement est exécuté dans l'application Androïd, le message est envoyé au e-Holographer qui met alors à jour son plateau holographique en 3D. Il prend en paramètre les numéros correspondant aux cases de départ et d'arrivée de la dernière pièce jouée (0 et 0 pour initialiser le plateau la 1ère fois). Il suffit donc d'utiliser la fonction sendmessage() dans le fichier javascript de notre application 2D pour mettre à jour la position des pièces sur notre plateau holographique.

Par la suite nous souhaiterions déclencher des animations de combats lorsqu'un mouvement engendre la prise d’une pièce adverse. Cependant nous n'avons pas encore intégré cette fonctionnalité. Il s'agirait simplement d'un message callback qui lirait une vidéo.

##### Les state object

Nous avons créé un state object qui affiche l'état de la connexion lorsque la package est déployé sur une sentinelle et qu'il est connecté à _Constellation_.

Nous aimerions créer des _state object_ permettant d'obtenir des informations sur une partie. Il serait alors possible de dresser le profil d'un joueur et de suivre l'évolution de son niveau.

Idées de _state object_ possibles :
-	Nombre de pièces perdues pendant la partie
-	Type des pièces perdues
-	Nombre de pièces abattues/tuées
-	Types des pièces abattues/tuées
-	Durée moyenne pour réaliser un coup
-	Pièce la plus souvent déplacée

### Conclusion

Vous savez maintenant réaliser un jeu d'échec holographique. 
