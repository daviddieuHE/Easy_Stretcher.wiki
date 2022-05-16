# Analyse de la sécurité

## Biens à protéger

- La base de donnée : il y réside des informations confidentielles relatives au patient et le bon fonctionnement du site via les procédures.
- Le serveur : communique avec la base de donnée et fait transiter les informations.
## Risques

Type de failles | Vulnérable ? | Contre-mesures en place ? | Probabilité
--- | ------------- | ---------- | -------------- 
Injection SQL | OUI| Aucune| 100%
Injection XSS | OUI| Aucune| 100%
Session Hijacking | OUI | Aucune | 100%
Brute force attack | OUI | Aucune | 100%
Drive-by Attacks | OUI | Aucune  | 100%
MITM | OUI | Aucune | 100%
Vulnerable and outdated components | OUI | Aucune | 100%
Monitoring | OUI | Aucune | 100%
Broken access control | Oui | Aucune | 100%
Backup server + DB | OUI | Aucune | 100%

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

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place?  Indiquez si vous l'avez implémentée ou non, et si oui : comment?  Décrivez brièvement les configurations mises en place.]

## Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

# Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

# Cadre légal

## Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

## Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

# Bilan

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]

## Sources 

* Consulté le 12-05-2022 :[fortinet](https://www.fortinet.com/resources/cyberglossary/types-of-cyber-attacks)
* Consulté le 12-05-2022 :[fortinet](https://www.oodrive.com/fr/blog/securite/top-10-differents-types-cyberattaques/)
* Livre : 
```Sécurité informatique
Ethical Hacking : Apprendre l'attaque pour mieux se défendre (6e édition)
P.468-542
```
