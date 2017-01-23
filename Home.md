# Welcome to the ShinoPy wiki!

ShinoPy est un projet dont le but est de m'aider à designer correctement un clone du jeu d'Arcade Shinobi de Sega, pour faciliter un port ultérieur sur la Megadrive à l'aide du toolkit SGDK.

![](http://screenmania.retrogames.com/arcade/05/arcade_0145_003.png)

J'ai déjà démarré ce port, mais je me heurte à deux difficultés : 
* les performances : le jeu n'atteint plus les 60 fps à partir du moment où 3 sprites dynamiques sont simultanément présents. Des optimisations hardware (utilisation du DMA pour les sprites ou la routine de scrolling) aideront, mais des optimisations software (par exemple l'astuce de la mise à jour retardée, ou l'utilisation conjointe de sprites dynamiques et de sprites statiques) seront appréciables. ShinoPy doit permettre de les inclure facilement dans le design du code
* le design général : mon projet est arrivé à un point où une réécriture totale du code est nécessaire, pour le rendre plus lisible, pour éliminer les fonctionnalités finalement inutiles, pour bien séparer les différents composants. C'est plus facile en Python !

Pour faciliter la transition Python -> C, le programme délègue toute la partie graphique à une bibliothèque que j'ai appelée [[GenePy]] (je suis très fier du nom) dont le but est d'offrir une interface assez similaire à l'interface bas niveau de SGDK,notamment : 
* la gestion de patterns 8x8 (VRAM)
* la gestion de deux planes, avec leur priorité
* la gestion de la SAT, avec la priorité

De plus, j'essaie d'utiliser un style de codage plus facilement transposable au C (des classes sans méthodes, pas de dictionnaires ou de tuples). Les inconvénients sont : 
* le programme est lent (à cause du système de planes/priorités). Ça pourrait être amélioré en utilisant PyOpenGL comme bibliothèque de base (plutôt que Pygame)
* le code perd un peu en lisibilité (mais reste plus facile à lire qu'en C).

## Architecture bas-niveau : GenePy

## Architecture haut-niveau

* [[Objects]]
* [[TSprites]]
* [[Collisions]]

## Ressources

* [[Musashi]]