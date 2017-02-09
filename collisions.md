# Collisions

## Collisions Object / background

Les collisions avec les décors sont gérées par un système de POI (Point Of Interest). 

Chaque object, à tout moment, doit avoir deux attributs à jour : `front` et `back` : `front` doit pointer dans la direction vers laquelle l'object se déplace, et `back` dans l'autre.

Par exemple, la collision avec le sol (pour les chutes) sera testée avec les points `(front, 1)` et `(back, 1)`.

La collision avec un mur sera testée avec `(front + 1, 0)`. Il n'est pas nécessaire de tester `(back, 0)`.

Attention : le sens de déplacement n'est pas forcément lié à l'orientation de l'object. Par exemple, lorsque l'object 1 est touché par un autre object 2, c'est le sens de déplacement de l'object 2 qui va donner celui de l'object 1 après collision. Cependant, l'object 1 garde l'orientation qu'il avait avant la collision.

À nettoyer : `is_flipped` doit être un attribut du TSprite, pas de l'Object. L'Object doit avoir un attribut `move_left` indépendant, sur lequel faire le test des `signate`.

## Collisions Object / Object

Les collisions entre objects sont gérées par un classique système de box (alignées sur les axes). Il y a trois types de boxes :
* les bounding boxes : qui servent à gérer les chocs non mortels entre personnages
* les hit boxes : tuent un personnage si elles collisionnent une bounding box
* les defense boxes : bloquent un projectile (bouclier des mongos ou sabres des ninjas)

Il y aura peut-être besoin d'une "weak box", pour les boss. Il est possible aussi que les defense box puissent être remplacées par un flag, mais je ne pense pas (un ninja peut se protéger de face mais être vulnérable à l'arrière).

Pour l'instant, les boxes sont stockées dans des tables "en clair", mais il sera peut-être plus économique de les stocker par références.