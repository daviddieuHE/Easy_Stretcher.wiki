# Qualité du code

## Normes de codage 

* CamelCase pour la déclaration de variables
* PascalCase pour la déclaration de fonctions
* Respect de l'indentation
* Nom des variables et des classes explicites et en anglais
* Rédaction de commentaires pour chaque fonction
* Utiliser visual studio code

## Organisation du code

* La connexion a la db est établie dans le fichier **EASY_STRETCHER/server.js**
* Les requêtes à l'API se trouvent dans le fichier **EASY_STRETCHER/frontend/request**
* Toute ressource concernant le front-end se trouve dans un emplacement dédié dans le dossier **EASY_STRETCHER/frontend**
* Les composant sont organisés de manière indépendante dans des sous-dossiers de **EASY_STRETCHER/frontend/srccomponents** le concernant, ils comportent chacun leur code react ainsi qu'un css dédié
* Les pages sont organisées de manière indépendante dans des sous-dossiers de **EASY_STRETCHER/frontend/src/pages** le concernant, ils comportent chacun leur code react ainsi qu'un css dédié

# Bilan global de la réalisation

## Historique des fonctionnalités

### 1. US01. **En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** voir la liste des patients internes en attente d’un examen dans mon service **Dans le but** de d’organiser mon temps de travail.

Date : 23 février 2022

Cette user story fût la première implémentée au projet car elle est le fondement du site sur lequel viennent se greffer la majorité des US suivantes coté infirmier. 

### 2. US02. **En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** demander à un brancardier d'aller chercher un patient **Dans le but** qu'il soit amené dans mon service pour lui faire passer un examen.

Date : 23 février 2022

Etant la fonctionnalité primaire de l'application, nous avons décidé de l'implémenter en premier pour que ça se greffe a la US01 afin de pouvoir commencer nos premières requêtes à la DB. 

### 3. US06. **En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** être notifié que le patient que j’ai demandé va bien être amené dans mon service et depuis combien de temps le brancardier à accepté la demande **Dans le but** d'organiser mon temps de travail.

Date : 23 février 2022

Nous avons continué à implémenter l'interface infirmier de manière à travailler la structure du code ainsi que poser les bases du MVP le plus tôt possible. A ce stade du développement, l'interface brancardier n'existe pas encore et est simulé par des changements de données manuels dans la base de données. En d'autres termes, au lieu d'approuver la demande coté brancardier pour en notifier l'infirmier, nous changeons manuellement le statut du patient dans la base de donnée pour vérifier que l'infirmier traite bien cette information et l'affiche sur sa page.


### 4. US08. **En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** demander à un brancardier de venir chercher un patient dans mon service **Dans le but** qu'il soit ramené dans sa chambre.

Date : 23 février 2022

De la même manière que dans la US02, le but est ici d'étoffer l'interface infirmier afin de le rendre utilisable le plus tôt possible. Cette US repose sur les mêmes principes que la US02 en termes de codes et de requêtes à savoir un POST qui modifie le statut du patient dans la DB afin d'être affiché à l'endroit prévu à cet effet. 


### 5. US14. **En tant qu** 'infirmier d’un hôpital **Je souhaite** m'identifier avant d'accéder à mon panel **Dans le but** d'assurer une confidentialité des données des patients

Date : 23 février 2022

Nous pensions dans un premier temps considérer cette US comme secondaire et l'implémenter à la fin, mais nous avons préféré l'implémenter avant de développer l'interface brancardier afin d'utiliser cette page de login comme pont pour nous permettre de jongler entre les 2 interfaces brancardier et infirmier. 


### 6. US15. **En tant que** brancardier d’un hôpital **Je souhaite** m'identifier avant d'accéder à mon panel **Dans le but** d'assurer une confidentialité des données des patients).

Date : 23 février 2022

Même explication que pour la US14 sus-mentionnée.

### 7. US03. **En tant que** brancardier d’un hôpital **Je souhaite** voir la liste des patients internes en attente d'un examen **Dans le but** d'évaluer ma quantité de travail.

Date : 23 février 2022

L'avantage d'avoir d'abord développé le côté infirmier est que nous avions déjà la structure du code que nous avons donc principalement adapté à un interface mobile. Les requêtes sont fondamentalement similaires et le principe de fonctionnement en terme d'affichage ou de bouton est le même.

### 8. US04. **En tant que** brancardier d’un hôpital **Je souhaite** être notifié quand un infirmier demande qu'un patient lui soit amené **Dans le but** d'aller chercher le patient pour l'emmener à l'infirmier.

Date : 23 février 2022

Afin d'aller plus loin dans cette user story, nous avons décidé d'implémenter également une notification sonore, ce qui ajoute une feature exclusive au brancardier et apporte une certaine richesse au code.


### 9. US05. **En tant que** brancardier d’un hôpital **Je souhaite** approuver une demande de brancardage **Dans le but** de notifier l'infirmier que le patient qu'il a demandé va bien lui être amené.

Date : 23 février 2022

Cette user story se base sur le même principe que la US02 à savoir une requête POST à la DB qui modifie le statut du patient. Ceci permet d'assurer le suivi dans la progression de celui-ci à travers les différentes étapes de brancardage.

### 10. US07. **En tant que** brancardier d’un service d’un hôpital **Je souhaite** notifier que le patient est bien arrivé dans le service **Dans le but** d'assurer le suivi du patient.

Date : 23 février 2022

Même explication que pour la US05 sus-mentionnée.


### 11. US09. **En tant que** brancardier d’un hôpital **Je souhaite** voir la liste des patients internes en cours d’examen dans service **Dans le but** d'évaluer ma quantité de travail et d’anticiper son retour en chambre.

Date : 23 février 2022

Pour cette user story, nous avons trouvé une méthode très simple afin de générer une nouvelle case transport pour le brancardier quand le patient est chez l'infirmier. Il nous suffit d'attribuer un numéro au statut de prise en charge par l'infirmier et d'afficher les patients étant soit en demande de transport, soit chez l'infirmier dans la liste de travail du brancardier.


### 12. US10. **En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** spécifier sous quelle modalité de transport je souhaite que le patient soit ameneé **Dans le but** de pouvoir réaliser son examen.

Date : 23 février 2022

Nous avons implémenté cette feature en dernier car elle ne fait pas partie du MVP. Il n'a pas été très compliqué de l'implémenter car nous avions déjà tous les outils en main pour la réaliser à ce stade du développement. Cette feature possède sa propre requête à l'API.


## Historique de conception

**23 février 2022 :** première implémentation réalisée, la db n'est pas encore liée au front et l'affichage est plus que douteux. A ce stade du développement, la structure d'une application React n'est pas encore maitrisée.

*1 mars 2022 : le site communique a la db via des requêtes, nous sommes interpellés afin de les remplacer par des méthodes.

**17 mars 2022 :** nous effectuons un refactoring complet du code en termes de structure de l'app (création de dossiers, de pages, de composants, de css dédiés).

**1 avril 2022 :** les méthodes sont implémentées afin de communiquer avec la db de manière plus rapide et sécurisée.

**15 avril 2022 :** implémentation de l'interface brancardier, ce qui a conduit à la gestion de pages et de token de login. A ce stade du développement, le login n'est pas fonctionnel.

**27 avril 2022 :** la page login est enfin débuguée et l'interface brancardier implémenté.


## Bugs résiduels / dette technique

Le chronomètre dépend du fuseau horaire du serveur, ici UTC +3, nous avons donc patcher ce problème avec une formule mathématique, mais cette solution n'est que temporaire et n'est fonctionnelle que dans notre cas particulier ou l'end-user se trouve a UTC +1 et le serveur a UTC +3.

# Bilan des implémentations individuelles d'US

## Bilan 1 DIEU David

US03. [**En tant que** brancardier d’un hôpital **Je souhaite** voir la liste des patients interne en attente d'un examen peu importe le service **Dans le but** d'évaluer ma quantité de travail](https://github.com/daviddieuHE/Easy_Stretcher/wiki/US03)

* [Bilan individuel](https://github.com/daviddieuHE/Easy_Stretcher/wiki/Bilan-personnel---David-Dieu)


## Bilan 2 GODEFROID Mehdi

US02. [**En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** demander à un brancardier d'aller chercher un patient **Dans le but** qu'il soit amené dans mon service pour lui faire passer un examen](https://github.com/daviddieuHE/Easy_Stretcher/wiki/US02)

* [Bilan individuel](https://github.com/daviddieuHE/Easy_Stretcher/wiki/Bilan-personnel---Mehdi-Godefroid)

## Bilan 3 LACROIX Harold

US01. [**En tant qu**’infirmer d’un service d’un hôpital **Je souhaite** voir la liste des patients interne en attente d’un examen dans mon service **Dans le but** de d’organiser mon temps de travail](https://github.com/daviddieuHE/Easy_Stretcher/wiki/US01)

* [Bilan individuel](https://github.com/daviddieuHE/Easy_Stretcher/wiki/bilanlacroix)


## Bilan 4 MOYEN Firmin

US04. [**En tant que** brancardier d’un hôpital **Je souhaite** être notifié quand un infirmier demande qu'un patient lui soit amené **Dans le but** d'aller chercher le patient pour l'emmener à l'infirmier](https://github.com/daviddieuHE/Easy_Stretcher/wiki/US04)

* [Bilan individuel](https://github.com/daviddieuHE/Easy_Stretcher/wiki/Bilan-personnel---Firmin-Moyen)