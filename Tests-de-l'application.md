# Présentation globale des tests

### technologie utilisée : 

Pour tous nos types de tests, nous avons decidé d'utiliser Cypress, il s'agit d'un framework open source dédié aux tests en tout genre et qui est compatible avec la grande majorité des frameworks JS. 

### les differents types de tests : 

Dans notre aplication, toutes nos fonctions sont des composents react, de ce fait la seule facon de les tester est de vérifier si ils s'affichent correctements. Ce qui est fait dans les scenarions de tests avec cypress, il n'y a donc pas de séparation claire entre les differnts types de tests dans les fichiers néanmoins, la majeure partie de l'aplications est bel et bien testée.


## Bilan General des tests : 

nombre de tests : 27

[Dossier des tests](https://github.com/daviddieuHE/Easy_Stretcher/tree/main/cypress/integration) 

les tests sont organisés sur base des différentes pages, ils s'assurent que les fonctionalités de la pages soient toutes fonctionnelles

### la page login : 

les tests de cette page s'assurent que tous les utilisateurs de l'aplication peuvent se connecter correctement et que le message d'erreur est affiché si les informations sont manquantes ou incorrectes.

![login_test](https://user-images.githubusercontent.com/64018210/168582660-5c0d6880-b5e4-471e-abca-acf20e70bcda.png)

[Tests pour cette page](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/cypress/integration/login_test.js)

### la page infirmier : 

les tests de cette page permettent de verifier que l'infirmier peurt choisir la date et appeler les patients dont il a besoin. 

![Infi_test](https://user-images.githubusercontent.com/64018210/168582894-a677d0e2-09e2-4a7d-b562-18c240a76f92.png)

[Tests pour cette page](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/cypress/integration/infirmier_test.js)

### la page brancardier : 

les tests de cette page s'assurent que le brancardier puisse choisir la date, accepter et depauser un patient. 

![Bran_test](https://user-images.githubusercontent.com/64018210/168583562-0d32ab67-1584-4cdc-b767-4f3cd4429bff.png)

[Tests pour cette page](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/cypress/integration/brancardier_test.js)

# Tests Individuels : 

## David Dieu : US03

Voir la liste des patients en tant que brancardier. 

[Link](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/cypress/integration/brancardier_test.js)

## Harold Lacroix : US01

Voir la liste des patients en tant qu'infirmier.

[Link](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/cypress/integration/infirmier_test.js)

## Godefroid Mehdi : US02

Demander d'aller chercher un aptient en tant qu'infirmier. 

[Link](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/cypress/integration/infirmier_test.js)

## Moyen Firmin : US04

Voir la liste des patients demandés en tant que brancardier. 

[Link](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/cypress/integration/brancardier_test.js)