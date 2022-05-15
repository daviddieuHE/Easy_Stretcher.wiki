## Bilan sur base des critères d'acceptations

| Critère | avancement | commentaire | 
|---------------|------------|-----------------|
| Visualiser la liste des patients en attente d'un examen |      oui | // | 
| Avoir accès aux informations suivantes : nom, prénom, point de départ, point d'arriver, n° de patient, date de naissance |   en partie | Il manque le point d'arriver| 
| Les informations doivent être en adéquation avec la date du jour |      oui | Récupération des patients selon le jour grâce à l'API | 
| L'interface doit être adapté a un ordinateur |      oui | Un fichier CSS dédié pour chaque composant| 
| Les différentes listes doivent être distinguable en un coup d'œil |      oui | Grâce au CSS| 
| Les différents patients sont présentés sous formes de cases comprenant l'ensemble des informations |      oui | Sauf le point d'arriver | 
| Les cases patients sont affichés de manières distinctes |      oui | Grâce au CSS | 
| un emplacement pour le bouton demander est anticipé et prévu dans cette case (Cfr. US02) |      oui | Implémentation d'un faut bouton pour visualiser l'espace qu'il prendrait |

## Bilan sur base des taches techniques 

| Tache | avancement | compétence acquise | 
|---------------|------------|-----------------|
| Mettre en place la base de donnée et la remplir avec des données patients | oui | Mise en place d'une base de donné fonctionnel |
| Récupérer les informations de la DB grâce a l'API | oui | Je suis capable de créer des requêtes GET |
| Afficher la liste des patients renvoyé par le back au front avec du React | oui | Manipulation de donnés renvoyées par une API |


## Difficultés rencontrées 

* Difficultés dans la mise en place du point d'arriver pour chaque patient dans la DB.


## Conclusion / piste d'amélioration de la US

* Améliorer la DB avec des tables de liaisons afin de savoir quel patient doit aller à quel endroit.