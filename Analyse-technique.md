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

URL (API Patients): [https://easystretcher.herokuapp.com/api/patients/Lundi](https://easystretcher.herokuapp.com/api/patients/Lundi)
![API](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/IMG/Capture%20d%E2%80%99e%CC%81cran%202022-05-02%20a%CC%80%2014.26.33.png)

L'API fonctionne de la manière suivante : 

Les réponses aux requêtes de l'utilisateur par le serveur seront renvoyées sous format JSON et contiendront toujours les informations suivantes :

* Un id (pour organiser les requêtes vers la base de données
* Date de naissance
* Nom
* Prénom
* Numéro de patient
* Localisation du patient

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

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]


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