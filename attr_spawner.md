# Spawner ![Version finale](https://github.com/7pri2/shmupgine/blob/develop/doc/wiki/version%20finale.png)

> _Cette classe herite de la classe [attribute](https://github.com/7pri2/shmupgine/wiki/class_attribute)_

## Introduction
L'attribut **spawner** est un attribut qui permet de faire apparaitre une entite dans la scene.

## Guide
Il faut commencer par donner un modele a l'attribut avec la methode `set_profile(entity* en)`; on peut donner en modele une entite qui appartient ou non a la scene. Classiquement pour un balle, on creera une entite qui n'appartient pas a la scene, puis on la definit comme modele du **spawner**. L'entite modele sera automatiquement cree dans la meme scene que l'*entite parente*.

## Documentation
Flag|Fonction
-|-
`f_spawn_at_parent`|Si active, fait apparaitre l'entite modele a l'origine de l'*entite parente* de l'attribut **spawner**

Methode|Fonction
-|-
`void	spawn()`|Fait apparaitre l'entite modele dans la scene
`void	set_profile(entity* en)`|Met l'entite `en` en tant qu'entite modele du **spawner**