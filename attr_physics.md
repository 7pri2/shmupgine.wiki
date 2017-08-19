# Physics ![Version depassee](https://github.com/7pri2/shmupgine/blob/develop/doc/wiki/version%20depassee.png)
> _Cette classe herite de la classe [attribute](https://github.com/7pri2/shmupgine/wiki/attr_graphicrenderer)_

## Introduction
L'attribut **physics** est l'attribut qui gere le mouvement des entites independamment de si l'entite est controllee ou non par le joueur. L'attribut consiste en deux caracteristiques:
- le **force**
- la **velocite**

La force est un vecteur (`sf::Vector2f`) qui permet de donner la direction et le sens du mouvement, la ou la velocite est la vitesse avec laquelle le deplacement va s'effectuer.

## Documentation
Methode|Fonction
-|-
void	set_force(sf::Vector2f force);|Attribue le vecteur `force` a l'attribut **physics** 
void	set_velocity(float velocity);|Attribue la velocite passee en argument a l'attribut **physics**