## Votre 1ère application pour e-Holographer

Nous allons créer notre 1ere application pour e-holographer. Il s'agit d'une simple application Androïd avec des boutons permettant de lire des images/vidéos.

Pour notre exemple, nous allons lancer des vidéos. Les vidéos 3D donnent, en effet, une meilleure impression d'hologramme que les images.

### Quelles vidéos ?

Il faut tout d'abord sélectionner les vidéos que l'on souhaite diffuser.

On peut facilement trouver des vidéos pour pyramide à hologramme sur internet. Il suffit alors de les ajuster au format de votre écran. 

Il est également possible de créer ses propres vidéos à partir de n'importe quelle vidéo existante. Pour cela on peut par exemple utiliser un logiciel de montage de vidéo capable de superposer 4 pistes vidéo à la fois. Il suffit alors de sélectionner notre vidéo, de la copier 4 fois, de la tourner selon le sens voulu et de placer les 4 copies sur la même vidéo. En image cela donne à peu près cela :

![ImageAProjeter_Méduse](https://github.com/nsobczak/e-Holographer/blob/master/Images/ImageMeduse.jpg)


### Le package

Un message callback prenant en paramètre un entier correspondant au numéro de la vidéo que l'on souhaite lancer.

On va simplement choisir de lancer une vidéo ou une autre.



### L'application de contrôle

Notre application de contrôle est une simple page application web. Nous créons d'abord une page html avec un titre et 2 boutons. Dans cette page, nous incluons les scripts de Constellation, notre js...

Nous lions ces 2 boutons dans notre javascript.



### Et pour les images alors ?

Pour afficher des images le principe est exactement le même que pour les vidéos.



### Conclusion

Il nous est maintenant possible de lire n'importe quelle image ou vidéo. Vous n'avez pas pu assister au dernier concert de votre groupe de rock préféré car toutes les places étaient vendues en 5 minutes suivant l'ouverture de la billetterie ? Qu'à cela ne tienne, pour peu que vous ayez récupérer une vidéo de ce concert vous pouvez maintenant le regarder sous forme d'hologramme comme si vous y étiez !
