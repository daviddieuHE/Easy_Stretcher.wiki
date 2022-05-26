# Déploiement de l'application : 
Notre projet n'a jamais eu pour ambition d'être déployé sur un server Web public, il est sensé se greffer à une infrastructure IT déjà existante dans un hipotal. L'app est légère et le nombre de requêtes au serveur est assez faible, ce qui est adapté pour tous les types de serveur même les moins bien équipés.<br/><br/>
Pour ces raisons, une analyse des besoins n'a pas beaucoup de sens. Cependant, pour des raisons de facilité, nous avons décidé de déployer notre application sur un hébergeur, nous allons donc nous servir de cette situation comme base pour cette analyse.

# Choix du serveur d'hébergement

Notre projet étant un prototype, le choix d'un hébergeur est plus pratique qu'autre chose. 
il nous permet de toujours avoir accès au site et ce, depuis n'importe où.

Notre choix s'est porté sur Heroku pour sa facilité d'utilisation ainsi que sa sécurisation, une option de rollback permet aussi de se se prémunir des pannes et de rapidement revenir à une version stable du site. 

# Avantages et limitations d'Heroku : 

Avantages : 

- Heroku est doté de différents modules complémentaires qui facilitent l’ajout de nouvelles fonctionnalités.

- Une option d'hébergement gratuite est proposée.

- Les normes de sécurité Heroku sont d’un très haut niveau.

Limitations de la solution : 

Heroku est certes une solution très attractive mais elle comporte cependant quelques limitations, dues soit à l'architecture d'Heroku en lui-même, soit pour faire assurer un partage équitable des ressources disponibles. En voici quelques exemples : 

- Max 1000 noms de domaines par app

- Max 4500 requêtes API par heures

- Max 1500 lignes de Log

- Max 256 process en même temps pour la version gratuite ( mais jusqu'à 32768 pour les versions payantes)

- ...

Quoi qu'il en soit, les ressources disponibles sont largement suffisantes pour les maigres besoin de notre application. 
