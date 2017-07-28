# Gmanager
> _Cet espace de nom va devenir un singleton_

## Documentation
Type|Variable|Fonction
-|-|-
`sf::Texture*`|`tex_bullet`|Texture de base des objets de type [bullet](https://github.com/7pri2/shmupgine/wiki/en_bullet)
`std::map<std::string, sf::Texture*>`|`textures`|Liste de des textures (cf [Textures](https://github.com/7pri2/shmupgine/wiki/engine_textures)) du projet

Type|Nom|Fonction
-|-|-
`void`|`new_texture(std::string name, std::string path, int width, int height)`|Alloue une nouvelle texture a la liste des textures de nom `name`, localisee au chemin `path`, de largeur `width` et de hauteur `height`. [Details](https://github.com/7pri2/shmupgine/wiki/engine_textures)