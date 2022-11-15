# API web

URL de base:

```
https://info-dij-sae0001.iut21.u-bourgogne.fr/api
```

## Gestion des comptes

### Inscription

+ Endpoint: `/account/signup`
+ Méthode: `POST`
+ Aucune authentification
+ Aucun paramètre
+ Contenu de la requête: Formulaire HTML avec les champs `username`, `email` et `captcha` (le jeton d'API reCAPTCHA)
+ Aucune réponse (le succès de la requête est indiqué par le statut HTTP 201 « Créé »)


