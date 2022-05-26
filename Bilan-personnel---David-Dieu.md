## Bilan sur base des critères d'acceptations

**En tant que** brancardier d’un hôpital **Je souhaite** voir la liste des patients interne en attente d'un examen **Dans le but** d'évaluer ma quantité de travail

| Critère | avancement | commentaire | 
|---------------|------------|-----------------|
| Une liste a l'affichage simple et clair au premier coup d'oeil |      oui | ergonomie ++ | 
| Avoir accès aux informations suivantes : nom, prénom, point de départ, point d'arriver, n° de patient, date de naisance, chambre, destination |      oui | un peu de mal a afficher la destination, mais finalement réussi grace a une table suplémentaire dans la db (service)| 
| Les informations doivent être en adéquation avec la date du jour |      oui | sample| 
| L'interface doit être adapté a un ordinateur |      oui | sample| 
| Les différentes listes doivent être distinguable en un coup d'œil |      oui | sample| 
| Les différents patients sont présentés sous formes de cases comprenant l'ensemble des informations |      oui | sample| 
| Les cases patients sont affichés de manières distinctes |      oui | sample| 
| La destination du patient est affichée dans la case patient (exemple G001 -> scanner01) |      oui | sample| 

## Bilan sur base des taches techniques 

| Tache | avancement | compétence acquise | 
|---------------|------------|-----------------|
| Mettre en place la base de donnée et la remplir avec des données patients | oui | table principale étant patient|
| Récupérer les informations de la DB grâce a l'API | oui | grâce a la requete getpatient |
| Afficher la liste des patients renvoyé par le back au front avec du React | oui | via paient.js |
| Création d'une table examen| oui | c'est à cet endroit que se trouve les informations relatives a l'examen, en liaison avec la table patient|
| Création d'une table service | oui | indispensable pour gérer la destination du patient ainsi que les différents postes d'infirmier|


## Difficultés rencontrées 


## Conclusion / piste d'amélioration de la US