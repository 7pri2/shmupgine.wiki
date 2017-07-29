# Textures
- _Cette partie du moteur est liee au singleton [gmanager](https://github.com/7pri2/shmupgine/wiki/engine_gmanager)_
## Introduction
La gestion des textures est integree a l'espace de noms _gmanager_; il s'agit d'une `std::map` de `sf::Texture` associees a des cles de type `std::string`. De la sorte, on attribue un nom a chaque texture que l'on charge, puis on distribue cette texture a l'envi en utilisant ce nom.

## Guide
Il faut utiliser la fonction `gmanager::new_texture` qui prend comme parametres, dans l'ordre suivant:

Type | Nom | Fonction
-----|-----|-----------
`std::string`|`name`|Cle associee a la texture
`std::string`|`path`|Chemin menant a la texture sur le disque
`int`|`width`|Largeur de la texture (peut etre inferieure a la largeur reelle de la texture)
`int`|`height`|Hauteur de la texture (peut etre inferieure a la hauteur reelle de la texture)

Cette fonctions doivent etre appelee autant de fois que necessaire pour garnir votre pool de ressource, apres initialisation du moteur, avant de creer les entites dans la mesure du possible.

/!\ Techniquement parlant, le faire n'importe ou tant que l'on utilise une texture qu'apres sa declaration marcherait tout autant, mais je ne garantis ni la lisibilite du code, ni les performances.