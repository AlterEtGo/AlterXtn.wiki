## Côté API :

* Faire en sorte que le DomainModel soit dans les vendors (namespace Alterxtn, une entrée par autonomous component)
* Faire en sorte que les controllers de AppBundle n'accepte que les requêtes `POST `et donc aucune requete de type `GET`, `PATCH`, `PUT `ou `DELETE`
* Mettre en place l'authentification par token dans AppBundle pour que l'API puisse authentifier la UI: 
  * à ce sujet, je vous recommande chaudement la lecture de [cette entrée du cookbook symfony](http://symfony.com/doc/current/security/guard_authentication.html)  plutot que le premier résultat que google renvoie, à savoir [How to Authenticate Users with API Keys](http://symfony.com/doc/current/security/api_key_authentication.html)
  * comme dans l'exemple du cookbook symfony, les credentials seront transmis dans les HTTPHeaders et non comme paramètres de l'URL
  * nous implémenterons donc notre propre Guard avec du HMAC : 
    * à ce sujet je vous recommande chaudement la lecture de [cet article traitant de HMAC](http://restcookbook.com/Basics/loggingin/) (sans tenir compte des parties OAuth et OAuth2). A noter toutefois que nous n'utiliserons pas de timestamp dans le digest, le nonce devant suffir à nous prévenir des replay attacks.
* **[Compléter Alterxn\Core](https://github.com/AlterEtGo/AlterXtn/wiki/Finaliser-Alterxtn%5CCore) avec notamment la mise en place du mécanisme de persistance du Write Model.**
  * Tester sur le POC en vérifiant que l'erreur est bien déclenchée si on cherche à initialiser le système 2 fois (il faudra donc utiliser la méthode `ReconstituteFromHistory()`).

## Côté UI :

* Mettre en place l'authentification des utilisateurs par login / password et stocker un objet `Auth`(au choix, dans le RootScope ou le Local Storage ou le Session Storage du navigateur), cet objet `Auth` étant décrit [ici dans la doc Firebase](https://firebase.google.com/docs/auth/android/manage-users)
* Toutes les routes héritant de l'abstract state Authorized doivent rediriger vers anonymous.login si l'utilisateur n'est pas authentifier :
  * pour ce faire, on utilisera l'attribut `resolve ` de l'abstract state Authorized pour vérifier que l'objet `Auth` est bien présent et valide
* créer un service `RequestTransformer` permettant d'envoyer les requetes (`POST` uniquement) à l'API en les signant en HMAC. [Voici un exemple de RequestTransformerService](https://github.com/Monofraps/angular-node-hmac-example/blob/master/static/js/app.js)
