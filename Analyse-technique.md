# Architecture 

![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/schema.png)

L'utilisateur interagit à partir d'une interface produite avec ReactJS. Les requêtes de l'utilisateur seront effectuées sur une base de données faites avec MySQL [PHPMyAdmin]. Ensuite, les réponses à ses requêtes seront renvoyées à l'utilisateur par l'intermédiaire d'un serveur NodeJS.

# Backend

**NodeJS avec Express**

1. Justification du choix 
* Syntaxe similaire à d'autres langages (C, C++, C#, D) (comparé à du Django)
* Plus facilement modulable (comparé à du Django)
* Moins complexe à mettre en place et en fonctionnalités dans le cadre de ce projet (comparé à du Django)
<a href = "https://www.educba.com/django-vs-node-js/?source=leftnav">1</a>

* Cross-plateformes => portabilité(comparé à ASP.NET)
<a href = "https://www.educba.com/node-js-vs-asp-net/?source=leftnav">2</a>

* CallBack (comparé à du PHP)
* Gestion des erreurs (comparé à du PHP)
* Gestion des requêtes de manière asynchrone et sous forme d'événements plus facile à mettre en place
<a href = "https://www.educba.com/node-js-vs-php-performance/?source=leftnav">3</a>

2. Organisation du code

![ORGA](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/Capture%20d%E2%80%99e%CC%81cran%202022-05-02%20a%CC%80%2014.19.00.png?raw=true)

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

Les requêtes seront faites sous forme POST ou GET en fonction de la nature de l'information demandée. Toutes les réponses à ces requêtes seront sous format JSON.

# API

## API Patients

Cette partie de l'API sert à récupérer la liste des patients du jour.

Fonctionnement : 
* Une requête GET est envoyée au endpoint suivant : [https://easystretcher.herokuapp.com/api/patients/Lundi](https://easystretcher.herokuapp.com/api/patients/Lundi)
* Le header de la réponse (200/304 -> OK) est renvoyée
* La réponse en elle-même contient la liste du jour (lundi, mardi, mercredi etc) sous forme d'un tableau d'objets JSON
* Exemple : 

```
Request URL: https://easystretcher.herokuapp.com/api/patients/Lundi
Request Method: GET
Status Code: 304 OK
Remote Address: 54.78.134.111:443
Referrer Policy: strict-origin-when-cross-origin
Access-Control-Allow-Headers: Origin, X-Requested-With, Content, Accept, Content-Type, Authorization
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, PATCH, OPTIONS
Access-Control-Allow-Origin: *
Connection: keep-alive
Content-Length: 0
Date: Mon, 02 May 2022 12:33:01 GMT
Etag: W/"351-x7yJ7fk7JSL2onHyMTmkEKS1QI8"
Server: Cowboy
Via: 1.1 vegur
X-Powered-By: Express
Accept: application/json, text/plain, */*
Accept-Encoding: gzip, deflate, br
Accept-Language: fr-BE,fr-FR;q=0.9,fr;q=0.8,en-US;q=0.7,en;q=0.6
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJyb2xlIjoxfQ.La1ifpJMnmo89NBNSfDzm5xqQRRx7PfV2oTNCpgybZw
Connection: keep-alive
Host: easystretcher.herokuapp.com
If-None-Match: W/"351-x7yJ7fk7JSL2onHyMTmkEKS1QI8"
Referer: https://easystretcher.herokuapp.com/
sec-ch-ua: " Not A;Brand";v="99", "Chromium";v="100", "Google Chrome";v="100"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "Windows"
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/100.0.4896.127 Safari/537.36
```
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

## API du login des brancardiers/infirmiers

Cette partie de l'API sert à se connecter à l'interface permettant d'avoir accès aux patients (liste, changement status etc).

Fonctionnement : 
* Une requête POST est envoyée au endpoint suivant : [https://easystretcher.herokuapp.com/api/login](https://easystretcher.herokuapp.com/api/login)(https://easystretcher.herokuapp.com/api/patients/Lundi)
* Le header de la réponse (200/304 -> OK) est renvoyée
* La réponse en elle-même contient le token de la session du brancardier/infirmier connecté.
* Exemple : 
Résponse header : 
```
Request URL: https://easystretcher.herokuapp.com/api/login
Request Method: POST
Status Code: 200 OK
Remote Address: 54.228.42.199:443
Referrer Policy: strict-origin-when-cross-origin
Access-Control-Allow-Headers: Origin, X-Requested-With, Content, Accept, Content-Type, Authorization
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, PATCH, OPTIONS
Access-Control-Allow-Origin: *
Connection: keep-alive
Content-Length: 79
Content-Type: text/html; charset=utf-8
Date: Mon, 02 May 2022 12:52:28 GMT
Etag: W/"4f-3RU61ZB+ReTkRsATB8aleerSYQw"
Server: Cowboy
Via: 1.1 vegur
X-Powered-By: Express
Accept: application/json, text/plain, */*
Accept-Encoding: gzip, deflate, br
Accept-Language: fr-BE,fr-FR;q=0.9,fr;q=0.8,en-US;q=0.7,en;q=0.6
Connection: keep-alive
Content-Length: 53
Content-Type: application/json
Host: easystretcher.herokuapp.com
Origin: https://easystretcher.herokuapp.com
Referer: https://easystretcher.herokuapp.com/
sec-ch-ua: " Not A;Brand";v="99", "Chromium";v="100", "Google Chrome";v="100"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "Windows"
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/100.0.4896.127 Safari/537.36
```
Réponse JSON (un token de connection) : 
```
eyJhbGciOiJIUzI1NiJ9.eyJyb2xlIjoxfQ.La1ifpJMnmo89NBNSfDzm5xqQRRx7PfV2oTNCpgybZw
```
## API changement status

Cette partie de l'API sert à changer le status d'un patient dans la base de données.

Fonctionnement : 
* Une requête POST est envoyée au endpoint suivant :[https://easystretcher.herokuapp.com/api/requestPatient/](https://easystretcher.herokuapp.com/api/requestPatient/)(https://easystretcher.herokuapp.com/api/patients/Lundi)
* Le header de la réponse (200/304 -> OK) est renvoyée
* La réponse en elle-même contient un 'OK' pour confirmer le changement de status
* Exemple : 
Résponse header : 
```
Request URL: https://easystretcher.herokuapp.com/api/requestPatient/20220001/true
Request Method: POST
Status Code: 200 OK
Remote Address: 54.228.42.199:443
Referrer Policy: strict-origin-when-cross-origin
Access-Control-Allow-Headers: Origin, X-Requested-With, Content, Accept, Content-Type, Authorization
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, PATCH, OPTIONS
Access-Control-Allow-Origin: *
Connection: keep-alive
Content-Length: 2
Content-Type: text/html; charset=utf-8
Date: Mon, 02 May 2022 12:55:13 GMT
Etag: W/"2-nOO9QiTIwXgNtWtBJezz8kv3SLc"
Server: Cowboy
Via: 1.1 vegur
X-Powered-By: Express
Accept: application/json, text/plain, */*
Accept-Encoding: gzip, deflate, br
Accept-Language: fr-BE,fr-FR;q=0.9,fr;q=0.8,en-US;q=0.7,en;q=0.6
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJyb2xlIjowfQ.y8b7k9nCOsHOQiFhSN04wsqIDss-jQoljFPyFZ3DarU
Connection: keep-alive
Content-Length: 2
Content-Type: application/json
Host: easystretcher.herokuapp.com
Origin: https://easystretcher.herokuapp.com
Referer: https://easystretcher.herokuapp.com/
sec-ch-ua: " Not A;Brand";v="99", "Chromium";v="100", "Google Chrome";v="100"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "Windows"
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/100.0.4896.127 Safari/537.36
```
Réponse JSON (renvoie ok car bien connecté avec un token) : 
```
OK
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

![](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/Capture%20d%E2%80%99e%CC%81cran%202022-05-02%20a%CC%80%2015.18.32.png) 

tb_patients : contient les informations propre a chaque patient.

tb_login : contient les information de login brancardier et infirmier.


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
* Développé par FaceBook et une communauté => plus de doc et de correction de bugs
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