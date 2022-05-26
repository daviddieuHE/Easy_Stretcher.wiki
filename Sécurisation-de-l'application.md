# Analyse de la sécurité

## Biens à protéger

- La base de données : il y réside des informations confidentielles relatives aux patients et le bon fonctionnement du site via les procédures.
- Le serveur : communique avec la base de donnée et fait transiter les informations.
## Risques

Type de failles | Vulnérable ? | Contre-mesures en place ? | Probabilité
--- | ------------- | ---------- | -------------- 
Injection SQL | OUI| Pour le moment aucune | 100%
Injection XSS | OUI/NON | Peut être effectuée à l'aide d'une injection SQL| 50%
Session Hijacking | OUI| Aucune | 100%
Brute force attack | OUI | Aucune | 100%
Drive-by Attacks | OUI | Aucune  | 100%
MITM | Oui/Non| Mise en place de HTTPS mais pas de redirection forcée | 25%
Vulnerable and outdated components | Non | Garder à jour les dépendances | 0%
Monitoring | NaN | Aucun système de monitoring a été mis en place | NaN
Broken access control | Oui | Certains utilisateurs DB ont des privilèges qu'ils ne devraient pas avoir| 100%
Backup server + DB | OUI OR NON | Effectué à la main| 50%

Outils utilisés : Burpsuite

## Scan 

![Scan](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/Security/Scan.png?raw=true)

### SQL Injection 1 

![Email](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/Security/SQLEmail.png?raw=true)
![EmailResponse](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/Security/SQLEmailResponse.png?raw=true)

### SQL Injection 2

![Password](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/Security/SQLPassword.png?raw=true)
![PasswordResponse](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/Security/SQLPasswordResponse.png?raw=true)

### SQL Injection 3

![Patients](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/Security/SQLPatients.png?raw=true)
![PatientsResponse](https://github.com/daviddieuHE/Easy_Stretcher/blob/main/Security/SQLPatientsResponse.png?raw=true)

## Contre-mesures

SQL Injection : 
* Vérifier les caractères dans les formulaires
* Vérifier tous les x secondes/minutes si la base de données ne contient pas de code javascript inséré à l'aide d'une injection SQL (forme de XSS)
'''
  if (req.body.email.includes('\"')){
    return("erreur")
  }
'''

## Suivi de la sécurisation

* Vérifier si les utilisateurs en base de données ont les bons privilèges (pas de GRANT ALL Privileges, un utilisateur pour READ (select), un utilisateur pour la création/mise à jour dans la base de données)
* Vérifier par ping que le site est actif toutes les x secondes/minutes
* Vérifier de manière régulière la base de données et faire un backup toutes les 24h

# Validation de la sécurité

* Burpsuite

# Cadre légal

## Contraintes légales

* Données médicales à chiffrer 
* Données médicales à anonymiser

## Mise en œuvre de ces contraintes

* Sha256 utilisé pour la signature des mots de passe

# Bilan

La sécurité n'ayant pas été prise en compte au démarrage du projet, nous avons dû l'implémenter par la suite de manière incomplète.

## Sources 

Voir bibliographie [22][23][24]
```
