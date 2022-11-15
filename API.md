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
+ Contenu: formulaire HTML avec les champs `username`, `email` et `captcha` (le jeton d'API reCAPTCHA)
+ Aucune réponse (le succès de la requête est indiqué par le statut HTTP 202 « Accepté »)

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
+ Aucune réponse (un statut de 202 indique le succès)

### Modification du mot de passe

+ Endpoint: `/account/setpassword`
+ Méthode: `POST`
+ Authentification basique
+ Aucun paramètre
+ Contenu: le nouveau mot de passe
+ Aucune réponse (un statut de 202 indique le succès)

### Déconnexion

+ Endpoint: `/account/logout`
+ Méthode: `POST`
+ Authentification par jeton
+ Aucun paramètre
+ Aucun contenu
+ Aucune réponse (un statut de 202 indique le succès)

## Univers

### Récupérer la liste des univers

+ Endpoint: `/world/all`
+ Méthode: `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Aucun contenu
+ Réponse au format JSON: une liste d'univers ayant un champ `Name`, un champ `Id`
  et un champ `Private` qui indique si l'univers a un mot de passe

### Récupérer l'univers de l'utilisateur

+ Endpoint: `/world/owned`
+ Méthode: `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Aucun contenu
+ Réponse au format JSON: un champ `Id` qui contient -1 si l'utilisateur n'a pas créé
  d'univers et un champ `Name`

### Récupérer les univers rejoints par l'utilisateur

+ Endpoint: `/world/joined`
+ Méthode: `GET`
+ Authentification par jeton
+ Aucun paramètre
+ Aucun contenu
+ Réponse au format JSON: une liste d'univers ayant un champ `Name` et un champ `Id`.



