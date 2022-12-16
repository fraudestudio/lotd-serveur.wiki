# API web

URL de base:

```
https://info-dij-sae0001.iut21.u-bourgogne.fr/api
```

## Compte

### Inscription

+ Endpoint: `/account/signup`
+ Méthode: `POST`
+ Aucune authentification
+ Aucun paramètre
+ Contenu au format JSON: un champ `Username`,  un champ `Email` et un champ `Captcha` (le jeton d'API reCAPTCHA)
+ Aucune réponse (le succès de la requête est indiqué par le statut HTTP 201 « Créé »)

### Connexion

+ Endpoint: `/account/signin`
+ Méthode: `POST`
+ Authentification basique (identifiant + mdp)
+ Aucun paramètre
+ Aucun contenu
+ Réponse au format JSON: un champ `Success` qui indique si la connexion a
  réussi, un champ `Validated` qui indique si l'utilisateur est validé, et
  un champ `SessionToken` qui contient le jeton de session.

### Récupération de informations utilisateur 

+ Endpoint: `/account/userinfo`
+ Méthode: `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Aucun contenu
+ Réponse au format JSON: un champ `Username` et un champ `Email`

### Modification de l'addresse mail

+ Endpoint: `/account/setemail`
+ Méthode: `POST`
+ Authentification basique
+ Aucun paramètre
+ Contenu: la nouvelle addresse mail
+ Aucune réponse (le succès de la requête est indiqué par le statut HTTP 204 « Aucun contenu »)

### Modification du mot de passe

+ Endpoint: `/account/setpassword`
+ Méthode: `POST`
+ Authentification basique
+ Aucun paramètre
+ Contenu: le nouveau mot de passe
+ Aucune réponse (un statut de 204 indique le succès)

### Déconnexion

+ Endpoint: `/account/signout`
+ Méthode: `POST`
+ Authentification par jeton
+ Aucun paramètre
+ Aucun contenu
+ Aucune réponse (un statut de 204 indique le succès)

## Univers

### Créer un univers

+ Endpoint: `/universe`
+ Méthode `POST`
+ Authentification par jeton
+ Aucun paramètre
+ Contenu au format JSON: un champ `Name` et un champ `Password`
  qui peut être `null` si l'univers est public
+ Aucune réponse (un statut de 201 indique le succès)

### Récupérer la liste des univers

+ Endpoint: `/universe/all`
+ Méthode: `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Aucun contenu
+ Réponse au format JSON: une liste d'univers ayant un champ `Name`, un champ `Id`
  et un champ `HasPassword` qui indique si l'univers a un mot de passe

### Récupérer l'univers de l'utilisateur

+ Endpoint: `/universe/owned`
+ Méthode: `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Aucun contenu
+ Réponse au format JSON: un champ `Id` (qui est `null` si l'utilisateur n'a pas créé
  d'univers) et un champ `Name`

### Récupérer les univers rejoints par l'utilisateur

+ Endpoint: `/universe/joined`
+ Méthode: `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Aucun contenu
+ Réponse au format JSON: une liste d'univers ayant un champ `Name` et un champ `Id`.

### Supprimer un univers

+ Endpoint: `/universe/owned`
+ Méthode: `DELETE`
+ Authentification par jeton
+ Aucun paramètre
+ Aucun contenu
+ Aucune réponse (un statut de 204 indique le succès)

### Récupérer les informations d'un univers

+ Endpoint: `/universe/[id de l'univers]`
+ Méthode: `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Contenu: Mot de passe de l'univers si nécessaire
+ Réponse au format JSON: les champs `Id`, `Name` et `HasPassword`, et un
  champ `Town` contenant l'id du village de l'utilisateur dans cet
  univers, si il en a un.

### Savoir si un village existe

+ Endpoint: `[idUnivers]`
+ Méthode: `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Contenu: Si le joueur a un village, revoie son ID, sinon rien
+ Réponse au format JSON: le champ `Town`


### Avoir la fonction majoritaire

+ Endpoint: `faction/[idUnivers]`
+ Méthode: `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Contenu: Si le joueur a un village, revoie son ID, sinon rien
+ Réponse au format JSON: le champ `MajorityFaction`

### Avoir le compte des villages

+ Endpoint: `count/[idUnivers]`
+ Méthode: `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Contenu: Si le joueur a un village, revoie son ID, sinon rien
+ Réponse au format JSON: le champ `MajorityFaction`

### Savoir si on peut avoir accès à l'univers

+ Endpoint: `access/[idUnivers]`
+ Méthode: `POST`
+ Authentification par jeton
+ id de l'univers, le mot de passe
+ Contenu: Si le joueur a un village, revoie son ID, sinon rien
+ Réponse au format JSON: le champ `MajorityFaction`


## Villages

### Créer un village

+ Endpoint: `create`
+ Méthode `POST`
+ Authentification par jeton
+ Aucun paramètre
+ Contenu au format JSON: un champ `IdUnivers`, un champ `Race`, et un champ
  `Password` optionnel
+ Aucune réponse (un statut de 201 indique le succès)

### Avoir le nom du village

+ Endpoint: `[idVillage]/name`
+ Méthode `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Réponse au format JSON: un champ `Name`

### Initialiser les bâtiments

+ Endpoint: `[idVillage]/init`
+ Méthode `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Réponse au format JSON: un booléen 


### Avoir le niveau des bâtiments

+ Endpoint: `[idVillage]/level`
+ Méthode `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Réponse au format JSON: un champ 'Key' qui contient le nom du bâtiment, un Champ Value qui contient le niveau 

### Savoir si un bâtiment est en construction

+ Endpoint: `[idVill]/[building]/construction/get`
+ Méthode `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Réponse au format JSON: un booléen 

### Mettre un bâtiment en construction

+ Endpoint: `[idVill]/[building]/construction/set"`
+ Méthode `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Réponse au format JSON: un booléen 

### Remplacer les ressources

+ Endpoint: `[idVill]/ressources/set"`
+ Méthode `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Réponse au format JSON: un booléen 

### Récupérer les ressources

+ Endpoint: `[idVill]/ressources/get`
+ Méthode `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Réponse au format JSON: un champ 'Or', un champ 'Bois et un champ 'Pierre', qui contiennent tous leurs quantités respectives

### Récupérer le temps de construction

+ Endpoint: `[idVill]/[building]/construction/gettime`
+ Méthode `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Réponse au format JSON: le temps

### Améliorer un bâtiment

+ Endpoint: `[idVill]/[building]/construction/up`
+ Méthode `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Réponse au format JSON: un booléens 

### Créer un personnage
+ Endpoint: `[idVill]/character/create"`
+ Méthode `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Réponse au format JSON: un booléens 

### Récupérer un perosnnage

+ Endpoint: `character/get/[idPerso]"`
+ Méthode `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Réponse au format JSON: un champ 'ID', 'Level', 'PV', 'PV_MAX', 'Name', 'PA_MAX', 'PM_MAX', 'IMG', 'ID_VILLAGE', 'CLASSE', 'RACE, 'ID_EQUIPEMENT' 

### Récupérer un équipement

+ Endpoint: `character/equipement/get/[idEquipement]"`
+ Méthode `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Réponse au format JSON: un champ 'ID', 'LevelWeapon', 'LevelArmor', 'ImgWeapon', 'ImgArmor', 'BonusWeapon', 'BonusArmor'

### Récupérer un équipement

+ Endpoint: `[idVillage]/character/get"`
+ Méthode `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Réponse au format JSON: un champ 'ID', 'Level', 'PV', 'PV_MAX', 'Name', 'PA_MAX', 'PM_MAX', 'IMG', 'ID_VILLAGE', 'CLASSE', 'RACE, 'ID_EQUIPEMENT' 


