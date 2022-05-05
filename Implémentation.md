# Qualité du code

## Normes de codage 

* CamelCase pour la déclaration de variable
* PascalCase pour la déclaration de fonction
* respect de l'indentation
* nom des variables et des classes explicites et en anglais
* rédaction de commentaire pour chaque fonction

## Organisation du code

* la connexion a la db est établie dans le fichier **EASY_STRETCHER/server.js**
* les requêtes à l'API se trouvent dans le fichier **EASY_STRETCHER/frontend/request**
* toutes ressource concernant le front-end se trouve dans un emplacement dédié dans le dossier **EASY_STRETCHER/frontend**
* les composant sont organisé de manière indépendante dans des sous dossiers de **EASY_STRETCHER/frontend/srccomponents** le concernant, ils comportent chacun leur code react ainsi qu'un css dédié
* les pages sont organisé de manière indépendante dans des sous dossiers de **EASY_STRETCHER/frontend/src/pages** le concernant, ils comportent chacun leur code react ainsi qu'un css dédié

# Bilan global de la réalisation

## Historique des fonctionnalités

### 1. US01. **En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** voir la liste des patients interne en attente d’un examen dans mon service **Dans le but** de d’organiser mon temps de travail.

Date : 23 février 2022

Cette user story fût la premiere implémentée au projet car elle est le fondement du site sur lequel viennent se greffer la majorité des US suivante coté infirmier. 

### 2. US02. **En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** demander à un brancardier d'aller chercher un patient **Dans le but** qu'il soit amené dans mon service pour lui faire passer un examen.

Date : 23 février 2022

Etant la fonctionnalité primaire de l'application, nous avons décidé d'en faire la première fonctionnalité venant se greffer a la US01 afin de pouvoir commencer nos premières requêtes à la DB. 

### 3. US06. **En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** être notifié que le patient que j’ai demandé va bien être amené dans mon service et depuis combien de temps le brancardier à accepter la demande **Dans le but** d'organiser mon temps de travail.

Date : 23 février 2022

Nous avons continué à implémenter l'interface infirmier de manière a travailler la structure du code ainsi que poser les bases du MVP le plus tot possible. A ce stade du développement, l'interface brancardier n'existe pas encore et est simulé par des changements de données manuels dans la base de donnée. En d'autres termes, au lieu d'approuver la demande coté brancardier pour en notifier l'infirmier, nous changeons manuellement le status du patient dans la base de donnée pour vérifié que l'infirmier traite bien cette informations et l'affiche sur sa page.

### 4. US07. **En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** notifier que le patient est bien arrivé dans mon service **Dans le but** d'assurer le suivi du patient.

### 5. US08. **En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** demander à un brancardier de venir chercher un patient dans mon service **Dans le but** qu'il soit ramené dans sa chambre.

### 6. US14. **En tant qu** 'infirmier d’un hôpital **Je souhaite** m'identifier avant d'accéder à mon panel **Dans le but** d'assurer un confidentialité des données des patients

### 7. US15. **En tant que** brancardier d’un hôpital **Je souhaite** m'identifier avant d'accéder à mon panel **Dans le but** d'assurer un confidentialité des données des patients).

### 8. US03. **En tant que** brancardier d’un hôpital **Je souhaite** voir la liste des patients interne en attente d'un examen **Dans le but** d'évaluer ma quantité de travail.

### 9. US04. **En tant que** brancardier d’un hôpital **Je souhaite** être notifié quand un infirmier demande qu'un patient lui soit amené **Dans le but** d'aller chercher le patient pour l'emmener à l'infirmier.

### 10. US05. **En tant que** brancardier d’un hôpital **Je souhaite** approuver une demande de brancardage **Dans le but** de notifier l'infirmier que le patient qu'il a demandé va bien lui être amené.

### 11. US09. **En tant que** brancardier d’un hôpital **Je souhaite** voir la liste des patients interne en cours d’examen dans service **Dans le but** évaluer ma quantité de travail et d’anticiper son retour en chambre.

### 12. US10. **En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** spécifier sous quelle modalité de transport je souhaite que le patient soit amener **Dans le but** de pouvoir réaliser son examen.

US11. **En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** spécifier des indications pour le patient nécéssaire à l'examen **Dans le but** que le brancardier s'assure qu'elles soient respectées avant de m'amener le patient.

US12. **En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** écrire un commentaire qui sera ajouté au dossier du patient **Dans le but** d'avertir quiconque d'une information (ex: patient violent).

US13. **En tant que** brancardier d’un hôpital **Je souhaite** écrire un commentaire qui sera ajouté au dossier du patient **Dans le but** d'avertir quiconque d'une information (ex: patient violent)



### User stories partiellement implémentée



### User stories à implémenter

## Historique de conception

[Explications de l'évolution éventuelle des choix de conception au cours du projet.  Par ex : Changement d'architecture, modification de certains choix technologiques, refactoring approfondi, ... ]

## Bugs résiduels / dette technique

* Demande de changement dans la DB (requête POST) non fonctionnelle au niveau de l'API.

# Bilan des implémentations individuelles d'US

## Bilan 1 DIEU David

US03. [**En tant que** brancardier d’un hôpital **Je souhaite** voir la liste des patients interne en attente d'un examen peu importe le service **Dans le but** d'évaluer ma quantité de travail](https://github.com/daviddieuHE/Easy_Stretcher/wiki/US03)

[Bilan sur ce qui a été réalisé : qualité de la réalisation, difficultés rencontrées,... ]

## Bilan 2 GODEFROID Mehdi

US02. [**En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** demander à un brancardier d'aller chercher un patient **Dans le but** qu'il soit amené dans mon service pour lui faire passer un examen](https://github.com/daviddieuHE/Easy_Stretcher/wiki/US02)

[Bilan sur ce qui a été réalisé : qualité de la réalisation, difficultés rencontrées,... ]

## Bilan 3 LACROIX Harold

US01. [**En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** voir la liste des patients interne en attente d’un examen dans mon service **Dans le but** de d’organiser mon temps de travail](https://github.com/daviddieuHE/Easy_Stretcher/wiki/US01)

[Bilan sur ce qui a été réalisé : qualité de la réalisation, difficultés rencontrées,... ]

## Bilan 4 MOYEN Firmin

[Lien vers la description de l'US implémentée]

[Bilan sur ce qui a été réalisé : qualité de la réalisation, difficultés rencontrées,... ]