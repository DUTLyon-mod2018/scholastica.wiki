1. créer le dossier en local

2. ouvrir git bash

3. aller jusqu'au dossier (cd xxx)

4. récupérer l'adresse https du dépôt

`https://github.com/DUTLyon-mod2018/scholastica.git`

5. dans git bash, copier

`git clone https://github.com/DUTLyon-mod2018/scholastica.git`

6. rentrer dans le dossier

`cd scholastica/`

7. créer une branche

`git checkout -b nom_de_la_branche`

8. vérifier les fichiers modifiés

`git status`

9. ajouter les fichiers modifiés sur la branche

`git add nom_du_fichier`

10. revérifier

`git status`

11. commiter

`git commit -m"commentaire"`

12. commiter sans utiliser l'option m

`git commit`

--> ça ouvre un fichier dans vim
tu écris ton message puis pour l'enregistrer et quitter il faut faire échap, puis :wq, puis entrée

13. envoyer sur le site

`git push origin nom_de_la_branche`