# Write-Up Trace Fantome [1/2]

- **Nom** : Trace Fantome [1/2]
- **Catégories** : Web
- **Points** : 422
- **Difficulté** : Facile

### Description :  
Le portail de supervision « Relais Aube » est encore en ligne. Quelqu'un est entré par le web et il est toujours quelque part à l'intérieur. Trouvez par où l'intrus est passé, prenez sa place côté admin, puis mettez la main sur le dossier scellé qu'il a laissé derrière lui. C'est le point de départ de toute l'enquête.

après avoir recupérer l'URL (via une api), on arrive sur la page d'accueil du challenges

![Acceuil](1.png)

On peut essayer de tester des URL comme /login ou /admin

![Admin login](2.png)

On tombe sur une page de connexion qui demande un nom d'utilisateur et un mot de passe  
On peut regarder le code source de la page pour avoir des pistes.

![source code html](3.png)

Il n'y a rien de significatifs ou d'intéressant dans le code mais on peut essayer des attaques classiques comme en testant des mdp "classique" ou alors, une **injection sql**
On teste avec l'username 'admin' et on essaie de bypass le mot de passe avec : ` ' or 1=1 -- `

### Explication de l'exploit : 

    ' or 1=1 --

ex d'une requete SQL : ` SELECT uid FROM Users WHERE name = '(nom)' AND password = '(mot de passe hashé)'; ` 
Dans le champ "password" mettre ' permet de fermer le champ, or 1=1 est toujours vrai ce qui valide le mdp forcement et -- est un commentaire sql donc cela permet d'éviter toute la suite de la requete

![Flag](4.png)

On obtient le flag grâce à l'exploit : 
FLAG : CNC{f92132b4559b07ab288429e1199b12f5}
