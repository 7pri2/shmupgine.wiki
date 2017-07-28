# Attribute
## Introduction
Un **attribut** est un element que l'on ajoute a une [entite](https://github.com/7pri2/shmupgine/wiki/class_entity). Il en existe un certain nombre, ils remplissent tous un role particulier, et certains ont meme des fonctions dependantes d'autres attributs.

Par exemple, une entite ne prend sens que par les attributs qu'elle possede, sans attribut, elle a seulement une position, mais ni deplacement, ni apparence, ni collision, etc... Par la meme, la meme entite, a laquelle on ajoute l'attribut [controls](https://github.com/7pri2/shmupgine/wiki/attr_control) devient en pratique le heros de la scene, car le joueur pourra controler cette entite.

## Guide
### Utiliser un attribut
Pour utiliser un attribut, il faut deja avoir une entite a laquelle on le lie. Des que l'on en a une, appelons-la `en`, il faut proceder en deux temps:
1. **Allocation de l'attribut**
2. **Parametrage de l'attribut**

##### Allocation
Dans le cas de l'**allocation de l'attribut**, c'est simple, il suffit d'utiliser la methode `allocate_attribute<T>()` avec `T` le type d'attribut, par exemple pour equiper l'entite `en` de l'attribut [`graphicrenderer`](https://github.com/7pri2/shmupgine/wiki/attr_graphicrenderer) nous faisons:

    en->allocate_attribute<graphicrenderer>();

##### Parametrage
Dans le cas du **parametrage de l'attribut**, il faut utiliser la methode `get_attribute<T>()` afin d'obtenir un pointeur vers l'attribut en question (et `NULL` si l'attribut n'existe pas), donnant acces a toutes les methodes de ce dernier. Par exemple, pour parametrer l'attribut [`spawner`](https://github.com/7pri2/shmupgine/wiki/attr_spawner), il faudra proceder comme suit:

    en->get_attribute<spawner>()->set_profile(entity_to_spawn);

> Dans cet exemple, l'entite entity_to_spawn est une entite prealablement cree

#### Exemple de creation d'entite heros
Dans cet exemple, nous allons creer une entite qui sera le heros du jeu, controlable par l'utilisateur et pouvant tirer des balles.

    int main() {
	/* Initialisation du moteur
	 * Creation de la scene
	 * Chargement des textures "heros" et "bullet" */

	entity *heros = new entity;
	entity *bullet = new entity;

	// On alloue les attributs a l'entite heros
	heros->allocate_attribute<graphicrenderer>();
	heros->allocate_attribute<controls>();
	heros->allocate_attribute<spawner>();

	// On alloue les attributs a l'entite bullet
	bullet->allocate_attribute<graphicrenderer>();
	bullet->allocate_attribute<physics>();
	bullet->allocate_attribute<destructor>();

	heros->get_attribute<graphicrederer>()->sprite.setTexture(gmanager::textures["heros"]);	// Texture du heros definie anterieurement
	heros->get_attribute<spawner>()->set_profile(bullet);	// On definit l'entite bullet comme modele de spawner

	bullet->get_attribute<graphicrenderer>()->sprite.setTexture(gmanager::textures["bullet"]); // Texture de la balle definie anterieurment
	bullet->get_attribute<physics>()->set_force(sf::Vector2f(0, -1)); // Force pointant vers le haut
	bullet->get_attribute<physics>()->set_velocity(140);
	bullet->get_attribute<destructor>()->f_when_out_of_bounds = true; // La balle est detruite en sortie de fenetre

	scene1.add_entity(heros);	// On ajoute l'entite heros, et non l'entite bullet

	/* Suite du code */

	return 0;
}

### Creer un attribut
Pour creer votre propre attribut, vous devez faire heriter votre classe de la classe `attribute`. Il faut aussi un constructeur prennant en parametre l'*entite parente* de l'attribut; pour une classe `foo`, le constructeur est `foo(entity* parent);`

## Documentation
