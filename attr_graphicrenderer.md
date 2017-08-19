# Graphicrenderer ![Version incomplete](https://github.com/7pri2/shmupgine/blob/develop/doc/wiki/version%20incomplete.png)
> _Cette classe herite de la classe [attribute](https://github.com/7pri2/shmupgine/wiki/class_attribute)_

>  _Cette classe est necessaire a au moins une fonctionnalite de l'attribut [destructor](https://github.com/7pri2/shmupgine/wiki/attr_destructor)_

## Introduction
La classe **graphicrenderer** est l'attribut de plus simple et elementaire du moteur; en effet, ca n'est qu'un _wrapper_ de la classe `sf::Sprite` de la bibliotheque [SFML](https://www.sfml-dev.org/index-fr.php) sur laquelle se base Shmupgine.

## Guide
Pour utiliser le **graphicrenderer**, il faut attribuer au sprite une **texture** (`sf::Texture`) avec la methode `set_texture(std::string texture_name)`. Le parametre de cette fonction est le nom de la texture souhaitee (voir [Textures](https://github.com/7pri2/shmupgine/wiki/engine_textures)).

Par exemple, si on suppose que la texture de nom *bullet* a ete prealablement cree, on attribue au `graphicrenderer` de l'entite `en` son apparence de la sorte:

    en->get_attribute<graphicrenderer>()->set_texture("bullet");

## Documentation
### Membres
Methode|Fonction
-|-
`void set_texture(std::string texture_name)`|Permet d'attribuer a l'*entite parente* l'apparence associee au nom `texture_name`