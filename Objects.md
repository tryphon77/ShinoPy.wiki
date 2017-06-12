# Objects

Object est une structure générique représentant tout objet susceptible d'avoir une « présence » (éventuellement invisible) à l'écran. Par exemple :
* tout personnage, ami ou ennemi, ainsi que tout projectile
* un générateur d'ennemis ; dans le niveau 1-1, on peut imaginer un objet invisible qui, tant qu'il est à l'écran, provoque l'apparition de punks à intervalles réguliers
* une zone mortelle, par exemple les trous dans les niveaux 4-2 et 4-3 (ou 5-1)
* les otages
* le panneau "Go!" en fin de stage

Lorsqu'un objet est visible, un [[TSprite]] lui est attaché, mais ce n'est pas obligatoire. De fait, les [[collisions]] sont du ressort de l'Object, pas du TSprite.

## Structure Object

## Méthodes

## Cycle de vie

Les objets sont d'abord lus à partir d'une table dans les données de niveaux, et stockés dans un tableau <persistent_objects>