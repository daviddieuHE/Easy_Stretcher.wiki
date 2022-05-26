# Description générale du projet

## Story telling et pitch

**1. Contexte**

Un infirmier du service d'imagerie médicale doit faire passer un examen à un patient interne à l'hôpital se trouvant dans le service de soins intensifs. Le patient ne sachant pas se déplacé tout seul, un brancardier est nécessaire afin de faire transiter le patient d'un endroit à l'autre. 
De manière traditionnelle, l'infirmier appelle le brancardier en lui demandant d'aller chercher le patient et en lui communiquant les informations par téléphone. Cette manière bien que fonctionnelle s'avère atteindre ses limites quand le brancardier ne peut pas décrocher son téléphone instantanément ou quand les données patients à communiquer sont complexes (ex : nom de famille particulier ou numéro de patient trop long).
Pour palier à cela un système de gestion de demande de brancardage en ligne a été imaginé.

**2. Présentation du client et de son domaine d'activité**

Le client est employé d'un hôpital, il s'agit d'un infirmier travaillant dans un service d'imagerie médicale.
L'application a aussi pour vocation d'être utilisé par les brancardiers travaillant dans ce même hôpital.

**3. Description du besoin**

Un infirmier souhaitant faire passer un examen à un patient interne à l'hôpital étant dans l'incapacité de se déplacer seul, il doit avertir un brancardier qu'il souhaite qu'on lui apporte ce patient dans son service. 
La communication par téléphone ayant ses limites (incapacité de décrocher, mauvais signal, grande quantité d'information précise à communiquer à l'oral), un échange d'information via une plateforme web voit ici son intérêt. 

**4. Objectif / valeur ajoutée du projet pour le client**

Faciliter la communication entre l'infirmier et le brancardier en utilisant une plateforme pour mettre en relation la demande de transfert d'un patient avec la prise en charge par le brancardage.
L'efficacité d'échange de données via un portail web pour l'infirmer et une interface mobile pour le brancardier augmentent l'ergonomie d'un point de vue d'échange d'information et rend donc le travail plus facile pour tous deux.
Fini les coups de téléphone qui grésilles dans les ascenseurs, l'épellation de nom de famille composés à 20 caractères  et la frustration d'arrêter une tâche importante pour répondre a un appel.
Une telle application peut également communiquer d'avantage d'informations sur le transfert du patient comme l'heure à laquelle il a été appelé, son état de transit, et même s'il est occupé dans un autre service et donc en incapacité d'être déplacé.

**5. Contraintes**

L'ergonomie doit être poussée a son paroxysme car chaque minutes comptent dans un hôpital et l'infirmer doit déjà se concentrer sur des tâches plus importantes que l'appel d'un patient.
L'interface brancardier doit être adaptée à un mobile car ils sont très souvent en déplacement dans l'hôpital. 

## Personas / utilisateurs

### infirmier 

Cet utilisateur est un personnel soignant de l'hôpital, devant se concentrer pleinement sur les soins administrés aux patient. Un grands nombres de facteurs peuvent rendre cette tache compliquée, comme notamment le transports des patients nécessitant a être soignés. Il est primordial pour cet utilisateur de pouvoir communiquer des informations efficacement afin de ne pas perdre de temps dans des taches futiles pour pouvoir se concentrer à 100% sur son travail de soin de santé.
L'infirmier a en permanence accès a un poste de travail comprenant un ordinateur fixe. Il dispose d'accès informatique et de connaissances suffisantes d'outils informatique pour s'adapter a l'utilisation de nouveau logiciel.
 

### brancardier

Le brancardier d'un hôpital a un rôle crucial dans le parcours de santé d'un patient. Ce membre du personnel permet en effet qu'un patient présent dans un service puisse recevoir des soins ou passer un examen dans un autre service de l'hôpital. Le brancardier est en permanence en déplacement dans l'hôpital, il a souvent les mains prisent par la tache qu'il est en train d'effectuer, a savoir déplacer un patient en lit ou en chaise. Il est donc difficile pour lui de répondre au téléphone lors d'un transport, et d'autant plus de prendre note des informations.
 

# Contacts avec le client

#### Organisation des interactions

1. [Compte-rendu du premier contact client](https://github.com/daviddieuHE/Easy_Stretcher/wiki/Compte-rendu-N%C2%B01)

2. [Compte-rendu du deuxième contact client](https://github.com/daviddieuHE/Easy_Stretcher/wiki/Compte-rendu-N%C2%B02)

3. [Compte-rendu du troisième contact client](https://github.com/daviddieuHE/Easy_Stretcher/wiki/Compte-rendu-N%C2%B03)

4. [Compte-rendu du quatrième contact client](https://github.com/daviddieuHE/Easy_Stretcher/wiki/Compte-rendu-N%C2%B04)

4. [Compte-rendu du cinquième contact client](https://github.com/daviddieuHE/Easy_Stretcher/wiki/Compte-rendu-N%C2%B05)



| Date         | Eléments discutés     | Feedback du client |
|--------------|-----------------------|--------------------|
|   11/01/2022           |      proposition du concept et discussion sur les besoins                 |       projet intéressant, réel gain en temps et ergonomie tant pour l'infirmier que le brancardier              |
|     21/02/2022         |   partage des premières US et des maquettes V0                   |     le plus important est la liste des patients contenant les informations principales à savoir nom, prénom, date de naissance, numéro de patient et sexe.               |
|         09/03/2022     |   partage de la maquette finale du MVP                    |  client satisfait de la maquette                  |
|         25/04/2022     |   Démo du projet                    |  client satisfait coté infirmier, demande une notification sonore coté brancardier                  |
|         28/04/2022     |   Démo de la notification brancardier                   |  client satisfait               |
|         22/05/2022     |   Version finale                  |  client très content des dernières features et du rendu final               |




# [Backlog](https://github.com/daviddieuHE/Easy_Stretcher/wiki/Backlog)

# Conception de l'UI

1. Présentation des principes de conception UI/UX 

**Interface utilisateur :** Il est primordial que l'UI soit en parfaite symbiose avec l'UX. L'utilisateur étant personnel d'un hôpital et soumis a une grosse charge de travail, l'efficacité de l'UI doit au mieux lui faciliter son travail et non lui rajouter de la complexité dans ses taches.
Notre site respecte les principes de base de l'UI, a savoir des polices lisibles, l'alignement des blocks et des boutons explicites. Le site est adapté a l'utilisateur afin de garantir une UX optimale a savoir un interface pensé pour bureau pour l'infirmier et pensé pour mobile pour le brancardier.

**Expérience utilisateur :** La simplicité du site apporte du confort a l'utilisateur ne devant pas chercher l'information et n'ayant qu'a cliquer. Le fait que notre application soit one pager sur mobile comme sur poste fixe limite également la complexité du site. L'UX du brancardier est particulièrement importante car cet utilisateur naviguera sur le site tout en étant en déplacement dans un hôpital et doit donc avoir une information rapide et efficace.


2. Design 

**Contraintes/choix du client**
* l'interface infirmier doit être ergonomique sur un ordinateur 
* l'interface brancardier doit être ergonomique sur un appareil mobile car ils sont constamment en déplacement
* le choix de la police et des couleur est arbitraire car le but premier est pratique

**maquettes du site**
* étape 0 : idée globale du concept ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/slide%200.png)
* étape 1 : La liste des patients étant en attente d'un examen (donc pas encore demandé pour déplacement) est visible coté infirmier comme brancardier ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/slide%201.png)
* étape 2: l'infirmier click sur "demandé" pour avertir le brancardier qu'il veut que ce patient soit prit en charge ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/slide%201%20click.png)
* étape 3 ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/slide%202.png)
* étape 4  ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/slide%202%20click.png)
* étape 5 ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/slide%203.png)
* étape 6 ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/slide%203%20click.png)
* étape 7 ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/slide%204.png)
* étape 8 ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/slide%204%20click.png)
* étape 9 ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/slide%205.png)
* étape 10 ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/slide%205%20click.png)
* étape 11 ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/slide%206.png)
* étape 12 ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/slide%206%20click.png)
* étape 13 ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/slide%207.png)