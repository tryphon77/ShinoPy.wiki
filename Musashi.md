# Joe Musashi

Héros du jeu, et forcément, le plus lourd et difficile à implémenter.

J'ai envisagé de couper le sprite en moitié haute / moitié basse (notamment les sauts) mais l'analyse minutieuses des sprites montre que si c'est le cas, les jambes peuvent avoir des tailles pas pratiques (34 pixels de haut). Ce n'est donc vraisemblablement pas le cas.

## États

Quelques remarques :
* quand on tire un shuriken en marchant, la pose est (jambes de la dernière pose de marche + bras tendu) (6 frames), puis revient à (jambes du stand + bras tendu) (2 frames). La question est : si à la fin de l'animation on continue à presser forward, a-t-on une frame de stand ou reprend-on directement la marche ?
* quand on donne un coup de sabre aérien en redescendant, si on touche le sol avant la fin de l'animation, c'est la fin de l'animation "coup de sabre accroupi" qui est jouée. C'est vraisemblablement le cas pour le coup de pied aérien.