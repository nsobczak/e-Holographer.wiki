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

Notre application de contrôle est une simple page application web. Nous créons d'abord une page html avec un titre. Afin de connecter notre application à Constellation, ous incluons les scripts de Constellation dans notre code :

<pre class="lang:js decode:true " >
&lt;script type="text/javascript" src="scripts/jquery-2.1.3.min.js"&gt;&lt;/script&gt;
&lt;script type="text/javascript" src="scripts/jquery.signalR-2.2.0.min.js"&gt;&lt;/script&gt;
&lt;script type="text/javascript" src="scripts/Constellation-1.8.0.js"&gt;&lt;/script&gt;
</pre> 

Nous allons maintenant ajouter 2 boutons à notre page : 

<pre style='color:#000020;background:#f6f8ff;'><span style='color:#595979; '>&lt;!--</span>Constellation<span style='color:#308080; '>--</span><span style='color:#308080; '>></span>
<span style='color:#308080; '>&lt;</span>p<span style='color:#308080; '>></span> <span style='color:#308080; '>&lt;</span>b<span style='color:#308080; '>></span>Etat <span style='color:#406080; '>:</span><span style='color:#308080; '>&lt;</span><span style='color:#308080; '>/</span>b<span style='color:#308080; '>></span> <span style='color:#308080; '>&lt;</span>span id<span style='color:#308080; '>=</span><span style='color:#800000; '>"</span><span style='color:#1060b6; '>state</span><span style='color:#800000; '>"</span><span style='color:#308080; '>></span>Non connecte<span style='color:#308080; '>&lt;</span><span style='color:#308080; '>/</span>span<span style='color:#308080; '>></span> a <span style='color:#308080; '>&lt;</span>i<span style='color:#308080; '>></span>Constellation<span style='color:#308080; '>&lt;</span><span style='color:#308080; '>/</span>i<span style='color:#308080; '>></span> <span style='color:#308080; '>&lt;</span><span style='color:#308080; '>/</span>p<span style='color:#308080; '>></span>

<span style='color:#308080; '>&lt;</span>button id<span style='color:#308080; '>=</span><span style='color:#800000; '>"</span><span style='color:#1060b6; '>demoPushVideo1</span><span style='color:#800000; '>"</span><span style='color:#308080; '>></span>Push <span style='color:#008c00; '>1</span><span style='color:#308080; '>&lt;</span><span style='color:#308080; '>/</span>button<span style='color:#308080; '>></span>
<span style='color:#308080; '>&lt;</span>button id<span style='color:#308080; '>=</span><span style='color:#800000; '>"</span><span style='color:#1060b6; '>demoPushVideo2</span><span style='color:#800000; '>"</span><span style='color:#308080; '>></span>Push <span style='color:#008c00; '>2</span><span style='color:#308080; '>&lt;</span><span style='color:#308080; '>/</span>button<span style='color:#308080; '>></span>
</pre>

Nous lions ces 2 boutons dans notre javascript.



### Et pour les images alors ?

Pour afficher des images le principe est exactement le même que pour les vidéos.



### Conclusion

Il nous est maintenant possible de lire n'importe quelle image ou vidéo. Vous n'avez pas pu assister au dernier concert de votre groupe de rock préféré car toutes les places étaient vendues en 5 minutes suivant l'ouverture de la billetterie ? Qu'à cela ne tienne, pour peu que vous ayez récupérer une vidéo de ce concert vous pouvez maintenant le regarder sous forme d'hologramme comme si vous y étiez !
