# Description générale du projet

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

# Contacts avec le client

1. Organisation des interactions

2. [Compte-rendu du premier contact client](https://github.com/daviddieuHE/Easy_Stretcher/wiki/Compte-rendu-N%C2%B01)

3. [Compte-rendu du deuxième contact client](https://github.com/daviddieuHE/Easy_Stretcher/wiki/Compte-rendu-N%C2%B02)


| Date         | Eléments discutés     | Feedback du client |
|--------------|-----------------------|--------------------|
|   11/01/2022           |      proposition du concept et discussion sur les besoins                 |       projet intéressant, réel gain en temps et ergonomie tant pour l'infirmier que le brancardier              |
|     21/02/2022         |   partage des premières US et de leurs maquettes                    |     le plus important est la liste des patients contenant les informations principales à savoir nom, prénom, date de naissance, numéro de patient et sexe.               |
|              |                       |                    |



# [Backlog](https://github.com/daviddieuHE/Easy_Stretcher/wiki/Backlog)

# Conception de l'UI

1. Présentation des principes de conception UI/UX 

[Explication de l'ergonomie de votre interface utilisateur, en référence aux principes vus au cours théorique]

2. Design 

**Contraintes/choix du client**
* l'interface infirmier doit être ergonomique sur un ordinateur 
* l'interface brancardier doit être ergonomique sur un appareil mobile car ils sont constamment en déplacement
* le choix de la police et des couleur est arbitraire car le but premier est pratique

**maquettes du site**
* idée globale du concept coté infirmier![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/Desktop%20-%201.png?raw=true)
* étape 1 : demander un patient ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/Desktop%20-%202.png)
* étape 2: la case patient est déplacée dans la colonne "demandé", son statut est en attente de prise en charge par le brancardier ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/Desktop%20-%203.png)
* étape 3: le brancardier est notifié qu'une demande de transport est demandée et peut l'accepter pour avertir l'infirmier de la prise en charge (forme de 3 ways handshake) ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/iPhone%2013%20mini%20-%201.png)
* étape 4 : le statut du patient change coté infirmié, il est notifié que le brancardier à bien prit en charge sa demande ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/Desktop%20-%204.png)
* étape 5 : le patient est arrivé chez l'infirmier, une fois terminé avec le patient l'infirmier peut clicker sur "retour" afin qu'un brancardier prenne en charge le patient pour le ramener dans sa chambre. ![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/Desktop%20-%205.png)


