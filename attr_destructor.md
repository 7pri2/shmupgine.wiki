# Destructor ![Version finale](https://github.com/7pri2/shmupgine/blob/develop/doc/wiki/version%20finale.png)
> _Cette classe herite de la classe [attribute](https://github.com/7pri2/shmupgine/wiki/class_attribute)_

> _Cette classe a besoin de la classe [graphicrenderer](https://github.com/7pri2/shmupgine/wiki/attr_graphicrenderer) pour au moins une fonctionnalite_

## Introduction
L'attribut **destructor** est un attribut qui permet de gerer
- Les **collisions** entre entites
- La **destruction** des entites

L'attribut permet de detruire l'*entite parente* lorsqu'elle rencontre une autre entitee si elle est presente dans sa liste de collision d'entites ou si cette entite fait partie d'un groupe d'entites present dans la liste de collision de groupes.

## L'attribut
### Collisions

L'attribut **destructor** permet de detecter des collisions, par le biais de deux listes
- La liste de collision d'entites
- La liste de collision de [groupes](https://github.com/7pri2/shmupgine/wiki/groupes)

La liste des collisions d'entites est une liste de pointeurs vers d'autres entites; au contact de l'une d'entre elles, l'*entite parente* du **destructor** va etre detruite. Elle est pratique pour une balle des ennemis du joueur par exemple, ou tout groupe d'entite qui ne croit pas.

La liste de collisions de groupes quant a elle est tres utile lorsque la liste d'entites contre laquelle on veut que l'*entite parente* se detruise croit, car elle tire les avantages des groupes en ne referencant que les groupes, leur permettant d'etre croissants de leur cote.

> Les collisions avec les entites ne peuvent fonctionner que si l'*entite parente* possede egalsement l'attribut [graphicrenderer](https://github.com/7pri2/shmupgine/wiki/attr_graphicrenderer).

### Hors des limites
**Destructor** permet aussi de detecter si l'*entite parente* sort de l'espace visible, par le biais du flag `f_when_out_of_bounds`. Lorsqu'il est active, l'*entite parente* sera automatiquement detruite lorsque l'origine de sa boite de collision sortira des limites de la fenetre.

## Documentation
### Flags
Flag | Fonction
-|-
`f_when_out_of_bounds` | Si active, provoque la destruction de l'*entite parente* lorsqu'elle sort de l'espace visible

### Methodes
Methode | Fonction
-|-
`void	add_collision_entity(entity* en)`|Ajoute l'entite `en` a la liste de collisions d'entites du **destructor**
`void	add_collision_group(std::string group)`|Ajoute l'entite `en` a la liste de collisions de groupes du **destructor**
`bool	is_out_of_bounds()`|Renvoie `true` si l'*entite parente* est en dehors des limites de la fenetre
`bool	collides(entity* en)`|Renvoie `true` si l'*entite parente* entre en collision avec l'entite `en`
`bool	collides_something()`|Renvoie `true` si l'*entite parente* entre en collision avec une quelconque entite dans l'une de ses listes de collisions
`void 	destroy()`|Commande la destruction de l'*entite parente*