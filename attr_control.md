# Control ![Version finale](https://github.com/7pri2/shmupgine/blob/develop/doc/wiki/version%20finale.png)

> _Cette classe herite de la classe [attribute](https://github.com/7pri2/shmupgine/wiki/class_attribute)_

> _Cette classe a besoin de la classe [spawner]() pour au moins une fonctionnalite_

## Introduction
L'attribut **control** est l'attribut qui permet au joueur de controler le mouvement de l'*entite parente* et de lui permettre de faire fonctionner l'attribut **spawner** de l'*entite parente* si elle le possede.

On controle la vitesse de l'*entite parente* avec le membre `move_speed` de l'attribut.

## Documentation
Membre|Fonction
-|-
`float	move_speed`|Contient la vitesse de deplacement de l'*entite parente*