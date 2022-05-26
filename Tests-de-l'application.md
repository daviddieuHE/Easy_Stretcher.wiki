# Présentation globale des tests

### technologie utilisées et justificatifs  : 

Pour les tests unitaires, nous avons decidé d'utiliser le combo "jest/React Testing Library", il s'agit d'un outil present par defaut dans toutes les aplications crées avec la commande "npx create-react-app". Cela rend donc cet outil tres populaire et par consequent sa documentation assez extensive. 

Au niveau des tests End to end, nous avons decidé d'utilister Cypress qui est un framework de tests end to end compatible non seulement avec React mais aussi avet la garande majorité des framework JS ce qui rend cet outil tres polyvalent et interresant a apprendre.

Pour tester notre API nous avons aussi utilisé Postman.

### les différents types de tests : 

Dans notre application, toutes nos fonctions sont des composants react, de ce fait la seule façon de les tester est de vérifier s'ils s'affichent correctement. Ce qui est fait grace à la React Testing Library. 

Des Scenarios de tests ont aussi été élaborrés grace a Cypress pour reproduire les comportement et le "Flow" des utilisateurs.

Postman nous permet de tester chacune de nos requêtes avec leurs paramètres s'il y en a affin de vérifier si les données renvoyées sont correctes. 


## Bilan General des tests : 

nombre de tests unitaires : 3 suites de test et 10 tests au total.

[Dossier des tests](https://github.com/daviddieuHE/Easy_Stretcher/tree/main/frontend/src/__tests__) 

les tests sont organisés sur base des différentes pages, ils s'assurent que les elements critiques de la page se chargent correctement. 

Nombre de tests End to End : 4 scenarios et un total de 23 tests se basant sur une utilisation logique du site pour chacun des utilisateurs.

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

### L'API :

Pour tester nos requêtes nous utilisons Postman, ce site nous permet de saisir l'URL de la requête et de voir la réponse quelle renvoi ainsi que son statut. Notre API étant privée nous devons aussi saisir le token d'autorisation pour le bon fonctionnement de la requête. 

![Api_test](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/Postman3.PNG)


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