# Shmupgine
## Presentation
Shmupgine est un moteur de jeux conçu pour créer des jeux de type «
Shoot’em up ». Il s’agit d’un ensemble de bibliothèques basées sur SFML. Ce pendant, avec de l’imagination, il est tout à fait possible d’en faire quelque-chose d’autre. Le coeur du système consiste en la mise en relation de trois classes :
la classe entity, attributeet scene. Une scène contient un ensemble d’entités qui elles-même contiennent un ensemble d’attributs. Pour fonctionner convenablement, ces classes-là empruntent des variables et fonctions de l’espace de nom shmupgine qui contient par exemple le chronomètre, la fenêtre du jeu, ainsi que des fonctions d’initialisation.