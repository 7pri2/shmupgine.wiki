# Script ![Version depassee](https://github.com/7pri2/shmupgine/blob/develop/doc/wiki/version%20depassee.png)
> _Cette classe herite de la classe [attribute](https://github.com/7pri2/shmupgine/wiki/class_attribute)_

## Introduction
L'attribut **script** permet de stocker une fonction qui va boucler a chaque frame. La ou avec shmupgine, nous decrivons le comportement des entites et leurs interactions avec des attributs, attribuer un attribut **script** a une entite permet de completer la description de la scene avec des comportements plus specifiques.

## Guide
Pour programmer avec un attribut **script**, il faut deja l'attribuer a une entite. Une fois cela fait, on peut utiliser une fonctionnalite de c++11, les fonctions anonymes, par exemple:

    en->get_attribute<script>()->set_loop_function( [&] -> void { /* ... */ } );

La fonction anonyme capture les variables par reference (`[&]`) afin de pouvoir avoir une action sur les autres entites. La fonction doit etre de type `void`.

### Exemple de script

Nous allons creer une entite dont le but sera uniquement de porter un script pour compter les points de vie du heros; on lui attache donc une fonction via l'attribut **script** qui permettra de faire ca :

	/* Nous creons une entite qui aura pour but de faire tourner le script que nous lui donnerons par la suite */
	entity *heros_life = new entity;	
	
	hero_life->allocate_attribute<script>();	// On lui attribue l'attribut script
	hero_life->get_attribute<script>()->set_loop_function(
		[&]() -> void {
			static heros_hp = 100;
			if(sc1.entity_exists(heros))  {
				if(heros->get_attribute<destructor>()->collides(bullet))
					heros_hp -= 10;
				if(heros_hp <= 0)
					heros->get_attribute<destructor>()->destroy();
			}
		}); 
	/* La lambda que nous lui attribuons permet de compter les points de vie du heros - entite controlee par le 
	 * joueur - et de leur retrancher 10 a chaque impact avec l'entite bullet */

> On n'attache pas d'autre attribut a l'entite, car on ne lui veut pas d'apparence ni de deplacement particulier, uniquement executer le script

## Documentation
Methode|Fonction
-|-
`void	set_loop_function(std::function<void()> loop)`|Definit la fonction `loop` passee en parametre comme fonction a boucler de l'attribut **script**