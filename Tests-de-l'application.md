# Présentation globale des tests

### technologies utilisées et justificatifs  : 

Pour les tests unitaires, nous avons décidé d'utiliser le combo "jest/React Testing Library", il s'agit d'un outil présent par défaut dans toutes les applications créées avec la commande "npx create-react-app". Cela rend donc cet outil très populaire et, par conséquent, sa documentation assez extensive. 

Au niveau des tests End to end, nous avons décidé d'utiliser Cypress qui est un framework de tests end to end compatible non seulement avec React mais aussi avec la grande majorité des framework JS ce qui rend cet outil très polyvalent et intéressant à apprendre.

Pour tester notre API nous avons aussi utilisé Postman.

### les différents types de tests : 

Dans notre application, toutes nos fonctions sont des composants React. De ce fait, la seule façon de les tester est de vérifier s'ils s'affichent correctement. Ce qui est fait grâce à la React Testing Library. 

Des Scénarios de tests ont aussi été élaborés grâce à Cypress pour reproduire les comportements et le "Flow" des utilisateurs.

Postman nous permet de tester chacune de nos requêtes d'API avec leurs paramètres, s'il y en a, afin de vérifier si les données renvoyées sont correctes. 

## Valeurs pour les tests : 

Pour tous les tests unitaires et End to End,  nous utilisons la date du 26 Mai ce qui nous permet d'obtenir des valeurs consistantes tout au long des tests.
Pour les tests d'API nous utilisons différents paramètres pour s'assurer du bon fonctionnement des requêtes. 

## code coverage : 

Malheureusement et en dépit du fait que le code ait été "instrumenté", le code coverage refuse toujours de se générer avec les outils "Istanbul" pour les tests unitaires et avec le plugin de code coverage de Cypress.

## Bilan General des tests : 

Nombre de tests unitaires : 3 suites de tests et 10 tests au total.

[Dossier des tests](https://github.com/daviddieuHE/Easy_Stretcher/tree/main/frontend/src/__tests__) 

Les tests sont organisés sur base des différentes pages, ils s'assurent que les éléments critiques de la page se chargent correctement. 

Nombre de tests End to End : 4 scenarios et un total de 23 tests se basant sur une utilisation logique du site pour chacun des utilisateurs.

[Dossier des tests](https://github.com/daviddieuHE/Easy_Stretcher/tree/main/cypress/integration) 

### La page login : 

Les tests de cette page s'assurent que tous les utilisateurs de l'application puissent se connecter correctement et que le message d'erreur soit affiché si les informations sont manquantes ou incorrectes.

[Tests pour cette page](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/cypress/integration/1_login_test.js)

### La page radio : 

Les tests de cette page permettent de vérifier que l'infirmier en charge de la radio puisse choisir la date et appeler les patients dont il a besoin. 

[Tests pour cette page](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/cypress/integration/2_radio_test.js)

### La page scanner : 

Les tests de cette page permettent de vérifier que l'infirmier en charge du scanner puisse choisir la date et appeler les patients dont il a besoin. 

[Tests pour cette page](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/cypress/integration/3_scanner_test.js)

### la page brancardier : 

Les tests de cette page s'assurent que le brancardier puisse choisir la date, accepter et déposer un patient. 

[Tests pour cette page](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/cypress/integration/4_brancardier_test.js)

![E2E](https://user-images.githubusercontent.com/64018210/170563765-3176228d-2242-4015-b841-eee9bbd1ea7b.png)


### L'API :

Pour tester nos requêtes, nous utilisons Postman. Ce site nous permet de saisir l'URL de la requête et de voir la réponse qu'elle renvoie ainsi que son statut. Notre API étant privée, nous devons aussi saisir le token d'autorisation pour le bon fonctionnement de la requête. 

![Api_test](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/Postman3.PNG)

Nous avons fait des petits scripts pour s'assurer que les requêtes fonctionnent bien: 

![Api_test2](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/Patient-Branc.PNG)


# Tests Individuels : 

## David Dieu : US03

Voir la liste des patients en tant que brancardier : 

La fonctionnalité est testée dans les tests unitaires ainsi que End to End dans les fichiers suivants : 

[Tests End to End](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/cypress/integration/4_brancardier_test.js)<br/>
[Tests Unitaires](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/frontend/src/__tests__/brancardier.test.js)

## Harold Lacroix : US01

Voir la liste des patients en tant qu'infirmier : 

La fonctionnalité est testée dans les tests unitaires ainsi que End to End dans les fichiers suivants : 

[Tests End to End](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/cypress/integration/2_radio_test.js)<br/>
[Tests Unitaires](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/frontend/src/__tests__/infirmier.test.js)

## Godefroid Mehdi : US02

Demander d'aller chercher un patient en tant qu'infirmier : 

La fonctionnalité est testée dans les tests End to End dans le fichiers suivants :

[Link](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/cypress/integration/2_radio_test.js)

## Moyen Firmin : US04

Voir la liste des patients demandés en tant que brancardier : 

La fonctionnalité est testée dans les tests unitaires ainsi que End to End dans les fichiers suivants : 

[Tests End to End](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/cypress/integration/4_brancardier_test.js) <br/>
[Tests Unitaires](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/frontend/src/__tests__/brancardier.test.js)
