# Joe Musashi

Héros du jeu, et forcément, le plus lourd et difficile à implémenter.

## États

Quelques remarques :
* quand on tire un shuriken en marchant, la pose est (jambes de la dernière pose de marche + bras tendu) (6 frames), puis revient à (jambes du stand + bras tendu) (2 frames). La question est : si à la fin de l'animation on continue à presser forward, a-t-on une frame de stand ou reprend-on directement la marche ?
* quand on donne un coup de sabre aérien en redescendant, si on touche le sol 