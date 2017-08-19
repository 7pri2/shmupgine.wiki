# Shmupgine-editor
## Presentation generale de l'UI

### Les differentes zones de la fenetre principale du logiciel
![Zones](https://github.com/7pri2/shmupgine/blob/develop/doc/wiki/UI/zones.png)

1. **Panneau des attributs**: on y retrouve la liste des attributs attaches a l'entite selectionnee
2. **Panneau des entites**: c'est le panneau qui liste les entites de la scene en cours, on peut y creer et supprimer des entites
3. **Barre de menu**: la barre de menu du logiciel, elle permet d'acceder a la configuration du projet, ou a la construction du jeu
4. **Plan de la scene**: c'est le plan de la scene, il ne represente pas exactement la scene telle qu'elle sera en jeu, mais offre un espace de travail visuel pour l'utilisateur du moteur

* a. **Bouton d'ajout d'attribut**: le bouton qui permet d'attacher un nouvel attribut a l'entite selectionnee
* b. **Bouton d'ajout d'entite**: le bouton qui permet d'ajouter une nouvelle entite a la scene
* c. **Bouton de suppression d'entite**: le bouton qui permet de supprimer une entite de la scene
* d. **Menu fichier**: le menu fichier permet de creer un nouveau projet ou de sauvegarder le projet courant
* e. **Menu configuration**: permet de changer la configuration du projet, le Makefile et d'ajouter des ressources graphiques au projet
* f. **Menu de construction**: permet de construire le projet

### Menu de configuration

![Config](https://github.com/7pri2/shmupgine/blob/develop/doc/wiki/UI/confs.png)
1. **Chemin du repertoire du projet**
2. **Chemin du compilateur**
3. **Chemin du moteur**
4. **Chemin de make**

* a. **Panneau du Makefile**: permet de visualiser et d'editer le Makefile
* b. **Gestionnaire de ressources graphiques**

### Gestionnaire de ressources graphiques
![Graphs](https://github.com/7pri2/shmupgine/blob/develop/doc/wiki/UI/graphics.png)
1. **Liste des textures**
2. **Visualisateur de texture**
3. **Proprietes de la texture**

* a. **Bouton d'ouverture de texture**: permet de selectionner parmi ses fichiers une image qui servira de texture

### Apercu des panneaux
![Zones2](https://github.com/7pri2/shmupgine/blob/develop/doc/wiki/UI/zones_fin.png)
1. **Liste des entites** avec une entite selectionnee
2. **Panneau d'attributs** avec les attributs attaches a l'entite *entity1*

* a. **Attribut [``controls``](https://github.com/7pri2/shmupgine/wiki/attr_controls)** qui permet de controler l'entite *entity1* au clavier
* b. **Attribut [``graphicrenderer``](https://github.com/7pri2/shmupgine/wiki/attr_graphicrenderer)** qui permet a l'entite *entity1* d'avoir une apparence