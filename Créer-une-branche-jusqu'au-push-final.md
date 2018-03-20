1. Créer la branche

`git checkout -b nom_de_la_branche`

2. Modifier les fichiers

3. Ajouter les fichiers modifiés à la branche

`git status`

`git add nom_du_fichier`

`git status`

Les fichiers modifiés doivent être en vert après avoir été ajoutés.

4. Commiter les changements

`git commit -m"commentaire"`

5. Envoyer les changements sur Github

`git push origin nom_de_la_branche`

6. Merger la branche avec le master

`git checkout master`

`git pull`

`git merge nom_de_la_branche`

`git push origin master`
