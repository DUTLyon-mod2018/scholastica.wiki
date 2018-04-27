![](https://raw.githubusercontent.com/DUTLyon-mod2018/scholastica/el_ecran_creat_enfants/documentation/wiki/CrAdulte.png)

## Accès à l'écran

L'écran est accessible en création/modification/consultation depuis les écrans [[CrEnfant]] ou [[RechAdulte]]. Si on accède à l'écran en modification ou consultation, les données concernant l'adulte choisi sont chargées depuis la BDD.

## Champs

* Nom : Nom de l'adulte (obligatoire)
* Prénom : Prénom de l'adulte (obligatoire)
* Profession
* Adresse
* Téléphone
* Email
* Lieu de travail
* Téléphone travail
* Horaires
* Décédé(e) : cochée si la personne est décédée
* Équipe enseignante : cochée si la personne fait partie de l'équipe enseignante de l'école
* Date de mise en poste : n'apparaît que si la case à cochée "Équipe enseignante" est cochée
* Date de fin de poste : n'apparaît que si la case à cochée "Équipe enseignante" est cochée

## Actions

* Valider : Enregistrer les données dans la base. S'il manque un champ obligatoire, il faut afficher un message d'erreur.
* Annuler : Revenir à l'écran précédent.