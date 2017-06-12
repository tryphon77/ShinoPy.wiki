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

### Au début du tableau

Les objets sont d'abord lus à partir d'une table dans les données de niveaux, et stockés dans un tableau `persistent_objects`. À chaque création, la méthode `init()` de l'objet est exécutée. C'est elle qui initialisera les champs, qui devra charger les patterns si l'objet est statique. 

Un autre tableau `temporary_objects` sera initialisé vide, pour stocker les projectiles.

### À l'apparition

La méthode `activate` est exécutée. Elle a principalement pour mission d'intégrer l'objet dans les listes actives et de mettre à jour l'update_function.

### À la destruction

Elle a lieu lorsque l'objet sort du champ de jeu, ou, pour certains ennemis, lorsque l'état `death` est achevé. Dans ce cas, c'est `death_update` qui doit préciser l'exécution de `release`.

Attention : les ennemis qui respawnent n'exécutent pas `release` en fin de `death_update`.

Dans ce cas la méthode `release` est exécutée, dont la principale mission est de supprimer l'objet des listes, de tuer le sprite, et de réinitialiser les flags.

## Flags

### Liste des flags

### Quelques exemples

#### Ennemi respawnable (punk)

#### Saber

#### Otage

## Comment déterminer le prochain objet ?


