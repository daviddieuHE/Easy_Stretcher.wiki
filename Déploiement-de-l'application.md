# Deploiement de l'application : 
Notre projet n'as jamais eut pour ambission d'etre deployé sur un server Web public, il est sensé se greffer a une infrastructue IT déjà existante dans un hipotal. L'app est légere et le nombre de requetes au server est assez faible, ce qui est addapté pour tout type de server meme les moins bien equipés.<br/><br/>
Pour ces raisons, une analyse des besoins n'as pas beaucoup de sens. Cependant, pour des raisons de facilité, nous avons décidé de deployer notre application sur un hebergeur, nous allons donc nous servir de cette situation comme base pour cette analyse.

# Choix du serveur d'hébergement

Notre projet étant un prototype, le choix d'un hebergeur est plus pratique qu'autre chose. 
il nous permet de toujours avoir acces au site et depuis nimporte où.

Notre choix s'est porté sur Heroku pour sa facilité d'utilisation ainsi que sa sécurisation, une option de rollback permet aussi de se se prémunir des pannes et de rapidement revenir a une version stable du site. 

# Aventages et limitation d'Heroku : 

Aventages : 

- Heroku est doté de différents modules complémentaires qui facilitent l’ajout de nouvelles fonctionnalités.

- Une option d'hebergement gratuite est proposée.

- Les normes de sécurité Heroku sont d’un très haut niveau.

Limitations de la solution : 

Heroku est certe une solution tres atractive mais elle comporte cependant queques limitations, dues soit a l'architecture d'Heroku en lui meme soit pour faire assurer un partage equitable des resources disopnibles. en voici quelques examples : 

- Max 1000 noms de domaines par app

- Max 4500 requetes API par heures

- Max 1500 lignes d'histoque de Log

- Max 256 precess en meme temps pour la version gratuite ( mais jusqu'a 32768 pour les version payantes)

- ...

Quoi qu'il en soit, les resources disponibles sont lagement suffisentes pour les maigres besoin de notre application. 
