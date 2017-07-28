# Graphicrenderer
> _Cette classe herite de la classe [attribute](https://github.com/7pri2/shmupgine/wiki/class_attribute)_

>  _Cette classe est necessaire a au moins une fonctionnalite de l'attribut [destructor](https://github.com/7pri2/shmupgine/wiki/attr_destructor)_

## Introduction
La classe **graphicrenderer** est l'attribut de plus simple et elementaire du moteur; en effet, ca n'est qu'un _wrapper_ de la classe `sf::Sprite` de la bibliotheque [SFML](https://www.sfml-dev.org/index-fr.php) sur laquelle se base Shmupgine.

## Guide
Pour utiliser le **graphicrenderer**, il faut - pour l'instant - attribuer au sprite une `texture` (`sf::Texture`) avec la methode `setTexture(sf::Texture&)` de la classe `sf::Sprite`.

## Documentation
### Membres
membre|fonction
-|-
`sf::Sprite sprite`|Le sprite contenant les information du rendu graphique de l'*entite parente*