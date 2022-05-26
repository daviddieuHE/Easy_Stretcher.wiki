# Architecture 

![](https://raw.githubusercontent.com/daviddieuHE/Easy_Stretcher/85da4e4d5909e1cfa5c4bc6f1edbfdbfaa4fd952/IMG/users.png)

L'utilisateur interagit à partir d'une interface produite avec ReactJS. Les requêtes de l'utilisateur seront effectuées sur une base de données faites avec MySQL [PHPMyAdmin]. Ensuite, les réponses à ses requêtes seront renvoyées à l'utilisateur par l'intermédiaire d'un serveur NodeJS.

# Backend

**NodeJS avec Express**

1. Justification du choix 
* Syntaxe similaire à d'autres langages (C, C++, C#, D) (comparé à du Django)
* Plus facilement modulable (comparé à du Django)
* Moins complexe à mettre en place et avec plus de fonctionnalités dans le cadre de ce projet (comparé à du Django)
<a href = "https://www.educba.com/django-vs-node-js/?source=leftnav">1</a>

* Cross-plateformes => portabilité (comparé à ASP.NET)
<a href = "https://www.educba.com/node-js-vs-asp-net/?source=leftnav">2</a>

* CallBack (comparé à du PHP)
* Gestion des erreurs (comparé à du PHP)
* Gestion des requêtes de manière asynchrone et sous forme d'événements plus faciles à mettre en place
<a href = "https://www.educba.com/node-js-vs-php-performance/?source=leftnav">3</a>

2. Organisation du code

![ORGA](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/Capture%20d%E2%80%99e%CC%81cran%202022-05-02%20a%CC%80%2014.19.00.png?raw=true)

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

Les requêtes seront faites sous forme POST ou GET en fonction de la nature de l'information demandée. Toutes les réponses à ces requêtes seront sous format JSON.

# API

## 5 requêtes:

| Enpoint| utilité |  
|---------------|------------|
| /patientsbrancardier/:date | Récupération des patients pour le jour choisi côté brancardier |
| /patientsinfirmier/:date/:service | Récupération des patients pour le jour choisi côté infirmier |
| /requestPatient/${id_patient}/${isBed} | Changer dans la DB le statut et la colonne "bed" d'un patient spécifique |
| /reset | Permet de remettre les statut de tous les patients à 0 |
| /login | Récupérer le rôle de l'utilisateur encodé (infirmier ou brancardier) |
| /inserpatient | Permet de rajouter un patient dans la DB |
| /comment | Permet d'ajouter un commentaire pour un patient spécifique |


## API Patients, "/patientsbrancardier/:date"

Cette partie de l'API sert à récupérer la liste des patients du jour sélectionnés pour le côté brancardier.

Fonctionnement : 
* Une requête GET est envoyée à l'URL suivant : https://easystretcher.herokuapp.com/api/patientsbrancardier/2022-05-10
* La requête prend le jour sélectionné en paramètre (exemple: 2022-05-10, le 10 mai 2022)
* Le header de la réponse (200/304 -> OK) est renvoyée
* La réponse en elle-même contient la liste des patients du jour sous forme d'un tableau d'objets JSON
* Exemple : 

```
Request URL: https://easystretcher.herokuapp.com/api/patientsbrancardier/2022-05-10
Request Method: GET
Status Code: 304 OK
Access-Control-Allow-Headers: Origin, X-Requested-With, Content, Accept, Content-Type, Authorization
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, PATCH, OPTIONS
Access-Control-Allow-Origin: *
X-Powered-By: Express
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJyb2xlIjoxfQ.La1ifpJMnmo89NBNSfDzm5xqQRRx7PfV2oTNCpgybZw
Connection: keep-alive
Host: easystretcher.herokuapp.com
```
* Exemple de réponse: 

```
[
    {
        "id_patient":20220001,
        "nom":"Van Keer",
        "prenom":"Kristina",
        "status":0,
        "last_changed_status":1651491041000,
        "bed":1,"chambre":"G001"
        ,"date_naiss":"1967-01-12T00:00:00.000Z"
    },
    {
        "id_patient":20220002,
        "nom":"Dupont",
        "prenom":"Michelle",
        "status":0,
        "last_changed_status":1651489904000,
        "bed":0,
        "chambre":"J001",
        "date_naiss":"1937-11-21T00:00:00.000Z"
    }
]
```

## API Patients, "/patientsinfirmier/:date/:service"

Cette partie de l'API sert à récupérer la liste des patients du jour sélectionnés pour le côté infirmier

Fonctionnement : 
* Une requête GET est envoyée à l'URL suivant : https://easystretcher.herokuapp.com/api/patientsinfirmier/2022-05-10
* La requête prend le jour sélectionné en paramètre (exemple: 2022-05-10, le 10 mai 2022), ainsi que le service dans lequel l'infirmer travail
* Le header de la réponse (200/304 -> OK) est renvoyée
* La réponse en elle-même contient la liste des patients du jour sous forme d'un tableau d'objets JSON
* Exemple : 

```
Request URL: https://easystretcher.herokuapp.com/api/patientsinfirmier/2022-05-10
Request Method: GET
Status Code: 304 OK
Access-Control-Allow-Headers: Origin, X-Requested-With, Content, Accept, Content-Type, Authorization
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, PATCH, OPTIONS
Access-Control-Allow-Origin: *
X-Powered-By: Express
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJyb2xlIjoxfQ.La1ifpJMnmo89NBNSfDzm5xqQRRx7PfV2oTNCpgybZw
Connection: keep-alive
Host: easystretcher.herokuapp.com
```
* Exemple de réponse: 

```
[
    {
        "id_patient":20220001,
        "nom":"Van Keer",
        "prenom":"Kristina",
        "status":0,
        "last_changed_status":1651491041000,
        "bed":1,"chambre":"G001"
        ,"date_naiss":"1967-01-12T00:00:00.000Z"
    },
    {
        "id_patient":20220002,
        "nom":"Dupont",
        "prenom":"Michelle",
        "status":0,
        "last_changed_status":1651489904000,
        "bed":0,
        "chambre":"J001",
        "date_naiss":"1937-11-21T00:00:00.000Z"
    }
]
```

## API du login des brancardiers/infirmiers, "/login"

Cette partie de l'API sert à se connecter à l'interface permettant d'avoir accès aux patients (liste, changement statut etc).

Fonctionnement : 
* Une requête POST est envoyée à l'URL suivant : https://easystretcher.herokuapp.com/api/login
* Le header de la réponse (200/304 -> OK) est renvoyée.
* La réponse en elle-même contient le token de la session du brancardier/infirmier connecté.
* Exemple : 
Résponse header : 
```
Request URL: https://easystretcher.herokuapp.com/api/login
Request Method: POST
Status Code: 200 OK
Access-Control-Allow-Headers: Origin, X-Requested-With, Content, Accept, Content-Type, Authorization
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, PATCH, OPTIONS
Access-Control-Allow-Origin: *
X-Powered-By: Express
Content-Type: application/json
Host: easystretcher.herokuapp.com
Origin: https://easystretcher.herokuapp.com
```
Réponse JSON (un token de connection) : 
```
eyJhbGciOiJIUzI1NiJ9.eyJyb2xlIjoxfQ.La1ifpJMnmo89NBNSfDzm5xqQRRx7PfV2oTNCpgybZw
```
## API changement status, "/requestPatient/${id_patient}/${isBed}"

Cette partie de l'API sert à savoir si le patient doit être amené en chaise roulante ou sur un brancard et à changer le statut d'un patient dans la base de données.

Fonctionnement : 
* Une requête POST est envoyée à l'URL suivant :https://easystretcher.herokuapp.com/api/requestPatient/2022001/false
* 2 paramètres requis: l'ID du patient et un Booléen pour savoir s'il faut une chaise roulante.
* Le header de la réponse (200/304 -> OK) est renvoyée
* La réponse en elle-même contient un 'OK' pour confirmer le changement de statut
* Exemple : 
Résponse header : 
```
Request URL: https://easystretcher.herokuapp.com/api/requestPatient/20220001/true
Request Method: POST
Status Code: 200 OK
Access-Control-Allow-Headers: Origin, X-Requested-With, Content, Accept, Content-Type, Authorization
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, PATCH, OPTIONS
Access-Control-Allow-Origin: *
X-Powered-By: Express
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJyb2xlIjowfQ.y8b7k9nCOsHOQiFhSN04wsqIDss-jQoljFPyFZ3DarU
Host: easystretcher.herokuapp.com
Origin: https://easystretcher.herokuapp.com
```
Réponse JSON (renvoie ok car bien connecté avec un token) : 
```
OK
```
## API reset, "/reset"

Cette partie de l'API sert à remettre le statut de tous les patients à 0 (cfr: diagramme statut), Elle n'est utilisée que par souci de praticité pour du débogage.

## API ajout patient, "/insertpatient"

Cette partie de l'API sert à ajouter un patient dans la DB et donc dans la liste de travail. Cependant, elle n'est pas utile à l'utilisateur (infirmier ou brancardier) car ce n'est pas à lui de rajouter des patients.

## API reset, "/comment"

Cette partie de l'API sert à ajouter un commentaire dans la section d'un patient spécifique.

Fonctionnement : 
* Une requête POST est envoyée à l'URL suivant : https://easystretcher.herokuapp.com/api/patientsinfirmier/2022-05-10
* Le header de la réponse (200/304 -> OK) est renvoyée
* La requête contient un payload avec un objet (id de l'examen et le commentaire)
* Exemple :

Résponse header : 
```
Request URL: https://easystretcher.herokuapp.com/api/comment
Request Method: POST
Status Code: 200 OK
Access-Control-Allow-Headers: Origin, X-Requested-With, Content, Accept, Content-Type, Authorization
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, PATCH, OPTIONS
Access-Control-Allow-Origin: *
Connection: keep-alive
Content-Length: 2
Content-Type: text/html; charset=utf-8
Date: Thu, 26 May 2022 15:18:24 GMT
X-Powered-By: Express
```
Request payload : 

```
{id_examen: 3, comment: "ne sait pas marcher"}
comment: "ne sait pas marcher"
id_examen: 3

```

# Base de données
**MySQL**

1. Justification du choix 

* Supporte les types natifs du JSON (comparé à du MariaDB)
* Est suffisant en terme de taille de données pour notre projet (comparé à du MariaDB)
<a href = "https://www.educba.com/mariadb-vs-mysql/?source=leftnav">Source</a>

* Utilise le SQL (standardisation) (comparé à du NoSQL)
* Modèle de table (comparé à du NoSQL)
<a href = "https://www.educba.com/mysql-vs-nosql/?source=leftnav">Source</a>

* Gratuit (comparé à Oracle)
* Peut être modifié afin d'être adapté à un environnement de développement quelconque (comparé à Oracle)
<a href = "https://www.educba.com/mysql-vs-oracle/?source=leftnav">Source</a>

* Supporte plus de types de données => optimisation (comparé à du SQLite)
* Supporte plusieurs connexions simultanées (comparé à du SQLite)
<a href = "https://www.educba.com/mysql-vs-sqlite/?source=leftnav">Source</a>

* Utilise le SQL (standardisation) (comparé à du MongoDB)
* Plus ancien, donc plus de documentation (comparé à du MongoDB)
<a href = "https://www.educba.com/mysql-vs-mongodb/?source=leftnav">Source</a>

2. Diagrammes

![](https://raw.githubusercontent.com/daviddieuHE/Easy_Stretcher/ea11d37034828bfcdce71c59dabf4ac9043a3b55/IMG/dbfinalefinale.png) 

* tb_login : contient les informations de login brancardier et infirmier.

![](https://raw.githubusercontent.com/daviddieuHE/Easy_Stretcher/e66feb571d468f7be2e6fec66909b89de959e4fb/IMG/tp_login.PNG)

* tb_services : cette table attribue a un infirmier le poste de travail qui lui correspond, elle est également utilisée pour appliques le filtre.

![](https://raw.githubusercontent.com/daviddieuHE/Easy_Stretcher/e66feb571d468f7be2e6fec66909b89de959e4fb/IMG/tb_services.PNG)

* tb_patients : contient les informations propre à chaque patient.

![](https://raw.githubusercontent.com/daviddieuHE/Easy_Stretcher/e66feb571d468f7be2e6fec66909b89de959e4fb/IMG/tb_patients.PNG)


* tb_examens : contient les informations relatives à l'examen que doit passer le patient. C'est à cet endroit qu'on peut trouver l'endroit où a lieu l'examen (radio ou scanner), l'heure de l'examen et surtout pour quel patient il est demandé, via l'ID patient de la tb_patient.

![](https://raw.githubusercontent.com/daviddieuHE/Easy_Stretcher/e66feb571d468f7be2e6fec66909b89de959e4fb/IMG/tb_examen.PNG)


* tb_comments : cette table permet de stocker les commentaires relatifs aux patients grâce a leur ID.

![](https://raw.githubusercontent.com/daviddieuHE/Easy_Stretcher/e66feb571d468f7be2e6fec66909b89de959e4fb/IMG/tp_comments.PNG)


L'état présent dans la table tb_patients permet de suivre l'évolution du patient à travers son parcours de soin afin de l'organiser dans la colonne adéquate en y appliquant un filtre.
![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/parcourstatus.png)

# Frontend 

**React JS**

1. Justification du choix du framework JS

* Utilisation du JS Open-Source (comparé à Angular)
* Utilise le format JSX (comparé à Angular)
<a href = "https://www.educba.com/reactjs-vs-angularjs/?source=leftnav">Source</a>

* Développement Web (comparé à du React Native)
* Utilisation des tags HTML (comparé à du React Native)
* Utilisation de DOM (vu que tags HTML) (comparé à du React Native)
<a href = "https://www.educba.com/react-native-vs-react/?source=leftnav">Source</a>

* Utilise le format JSX (comparé à du Vue.JS)
* Développé par Facebook et une communauté => plus de doc et de correction de bugs
<a href = "https://www.educba.com/vue-js-vs-react-js/?source=leftnav">Source</a>

2. Justification du choix pour la mise en œuvre du CSS (Framework?)

3. Organisation du code

![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/Capture%20d%E2%80%99e%CC%81cran%202022-05-02%20a%CC%80%2014.19.32.png)
4. Apparence


![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/279303179_3022278794750993_8250835536658313333_n.png)

![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/Capture%20d%E2%80%99e%CC%81cran%202022-05-02%20a%CC%80%2014.29.00.png)

*Les boutons 'Demander' amènent le patient correspondant dans la section 'Patients Demandés'.


5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]