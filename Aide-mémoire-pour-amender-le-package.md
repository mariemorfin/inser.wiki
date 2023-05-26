## Cloner le repo sur un nouvel ordinateur

### Création d'un token

* Se rendre sur https://github.com/settings/tokens

* Cliquer sur Generate New Token > Generate New Token (Classic)

* Donner un nom explicite au token (celui du pc à relier à github)

* Sélectionner les scopes: repo, worflow et user.

* Copier le token dans un fichier temporaire.

* Ouvrir Rstudio et lancer dans la console : `gitcreds::gitcreds_set()`

* Copier votre token dans le prompt qui s'affiche et appuyer sur Entrée.

Voilà tout est paré !

Lien utile : https://happygitwithr.com/https-pat.html


### Clone

* Se rendre sur le repo : https://github.com/mariemorfin/inser/

* Cliquer sur le bouton Code et récupérer l'url https.

* Dans Rstudio, cliquer sur File > New Project > Version Control > Git

* Copier l'url du projet et lui donner un nom si ce n'est pas déjà le cas pui cliquer sur "Create projet"

Une nouvelle session s'ouvre avec le projet inser !


### Différence entre check() et test()

`devtools::check()` : checke la structure du package

`devtools::test()` : teste que le code produit les résultats attendus


### Mettre à jour le package en local par rapport au serveur

* Dans l'onglet git cliquer sur pull pour rappatrier les derniers changement du serveur distant en local.

* Pour voir l'adresse du serveur distant aller dans le Terminal Rstudio et taper `git remote -v`

Pull : je rappatrie de les changements depuis le serveur vers mon pc.
Push : J'anvoie les changements de mon pc vers le serveur.

### Faire une modification 

8 Ouvrir une issue pour lister décrire le problème et/ou le pourquoi de la
modification.

* Dans Rstudio s'assurer qu'on est sur la branche `main`

* Pull pour s'assurer qu'on est à jour de main

* Cliquer sur New Branch dans l'onglet git.

* Créer une branche en lui donnant un nom en minuscule avec les mots séparés par des tirets `make-arrows-visible`.
On peut aussi les préfixer avec le numéro de l'issue dédiée.

* Faire la modification dans le flat file.
    - On modifie le code de la fonction et les tests si nécessaire.
    - Si on utilise une nouvelle fonction en dépendance on oublie pas d'amender la doc `#' importFrom package nom_fonction'`
    - En cas de bug toujours ajouter le test nécessaire

* Inflate le flat file, cf dernier chunk `dev-inflate`

* Lancer un `devtools::check()` pour s'assurer que tout va bien

* Un fois que le check passe, on faire un commit :
  - Dans l'onglet git on sélectionne tous les fichiers que l'on veut voir sur la photo
  - On clique sur commit, une fenêtre s'ouvre, on met un message explicite qui explique le pourquoi et le comment voire qui identifie l'issue associée

Exemple de message de commit

```
fix: tolerate non valide geometry in create_maps

- Make sure to make polygons valid prior to compute centroids.

Issue #5
```

8 Cliquer sur la flèche Push dans l'onglet git pour envoyer les nouveaux commits sur le serveur

* Rendez-vous sur le repo github. Il devrait y avoir un bandeau jaune vous
invitant à créer un Pull request.

* Cliquer sur le bouton "Compare and Pull Request"

* Créer la Pull Request. Ne pas hésiter à remagner la description pour que
celle-ci soit explicite.

* Une fois le Pull Request créer s'assurer que les checks de l'intégration
continue (github actions) passent.

* Lorsque tout est au vert, cliquer sur Merge Pull Request.
