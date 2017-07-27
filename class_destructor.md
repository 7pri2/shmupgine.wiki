# Destructor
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