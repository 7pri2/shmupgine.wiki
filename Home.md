![Logo shmupgine](https://github.com/7pri2/shmupgine/blob/develop/doc/shmupgine-logo.png)
## Presentation
Shmupgine est un moteur de jeux et une bibliotheque basée sur [SFML](https://www.sfml-dev.org/index-fr.php), conçue pour créer des jeux de type [« Shoot’em’up »](https://fr.wikipedia.org/wiki/Shoot_em_up). Cependant, avec de l’imagination, il est tout à fait possible d’en faire quelque-chose d’autre. 

Le coeur du système consiste en la mise en relation de trois classes:
* **[entity]()**
* **[attribute](https://github.com/7pri2/shmupgine/wiki/class_attribute)**
* **[scene]()**

Un ensemble d’**entités** contient un ensemble d’**attributs**, *entites* qui sont elles enregistrees dans des **scenes**. Pour fonctionner convenablement, ces classes-là empruntent des variables et fonctions de l’espace de nom *shmupgine* qui contient par exemple le chronomètre, la fenêtre du jeu, ainsi que des fonctions d’initialisation.