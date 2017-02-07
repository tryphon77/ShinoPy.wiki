# Collisions

## Collisions Object / background

## Collisions Object / Object

Les collisions entre objects sont gérées par un classique système de box (alignées sur les axes). Il y a trois types de boxes :
* les bounding boxes : qui servent à gérer les chocs non mortels entre personnages
* les hit boxes : tuent un personnage si elles collisionnent une bounding box
* les defense boxes : bloquent un projectile (bouclier des mongos ou sabres des ninjas)

Il y aura peut-être besoin d'une "weak box", pour les boss. Il est possible aussi que les defense box puissent être remplacées par un flag, mais je ne pense pas (un ninja peut se protéger de face mais être vulnérable à l'arrière).