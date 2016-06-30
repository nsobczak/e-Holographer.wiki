#	Connecter au serveur Constellation


## Le choix de l'ordinateur qui controle le e-Holographer

Le e-Holographer peut-être contrôllé par un Raspberry ou par un plus gros pc tournant sous Windows.

Typiquement, pour afficher de simples images, un raspberry suffit. Pour interragir avec des vidéos, nous recommandons plutôt d'utiliser un ordinateur avec une garte graphique. Nous avons conçu notre e-Holographer avec un tiroir, nous pouvons nous permettre d'y placer un ordinateur fixe (puissant).

Dans les 2 cas, il suffit de brancher l'écran avec un cable vga ou hdmi suivant le moniteur choisi.



## Comment connecter ?

Pour contrôler un hologramme, il faut réaliser une application en 2 parties. Nous avons un package déployé sur la sentinelle e-Holographer et une application sur smartphone/tablette pour contrôler notre package. L'application est optionnelle mais elle permet à l'utilisateur d'avoir une interface de contrôle plus sympathique et modifiable à volonté.



### Package e-Holographer

Pour chaque application créée, il faut créer un package à déployer sur le e-Holographer.

Si l'on utilise un rapsberry, il est nécessaire de créer le package en python. Si l'on utilise un ordinateur, il est possible de créer le package dans plusieurs langages, notamment en python. Il est donc préférable de créer le package en python afin de pouvoir l'utiliser sur plusieurs systèmes d'exploitation et plusieurs types d'ordinateur.



### Application de contrôle

Il est très facilement possible de réaliser des applications pour smartphone/tablette en utilisant Cordova. Cordova nous permet, en effet, de transformer une simple application web en application Androïd, Ios, Blackberry OS, ...

Il suffit donc de créer une page web html, d'y ajouter des boutons permettant par exemple d'afficher des images ou de lancer des vidéos. Il faut ensuite ajouter une action au moment où l'on appuie sur le bouton. Pour réaliser cela, il faut créer une page javascript, lier les boutons, ajouter l'envoi d'un message Callback à l'appui d'un bouton. Il est très facile d'envoyer un message en javascript grâce à la fonction "sendmessage()" de la solution Constellation.


***

Les étapes pour connecter le rapsberry à Constellation :
- Installation de raspbian sur un raspberry 3
- Installation d'une sentinelle constellation sur le raspberry
- Connexion de la sentinelle au serveur de constellation


***

idée : votre 1ere appication pour e-holographer = 1 appli smarthone avec des boutons qui permettent de lire des images/vidéos
