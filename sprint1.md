* Faire en sorte que le DomainModel soit dans les vendors
* Faire en sorte que les controllers de AppBundle n'accepte que les requêtes `POST `et donc aucune requete de type `GET`, `PATCH`, `PUT `ou `DELETE`
* Mettre en place l'authentification par token dans AppBundle (à ce sujet, [voir cette entrée du cookbook symfony](http://symfony.com/doc/current/security/api_key_authentication.html))
* [**Compléter Alterxn\Core**](https://github.com/AlterEtGo/AlterXtn/wiki/Finaliser-Alterxtn%5CCore) avec notamment la mise en place du mécanisme de persistance du Write Model.
* Tester sur le POC en vérifiant que l'erreur est bien déclenchée si on cherche à initialiser le système 2 fois (il faudra donc utiliser la méthode `ReconstituteFromHistory()`).