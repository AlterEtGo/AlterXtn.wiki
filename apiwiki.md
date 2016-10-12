## L'API est composée des [autonomous components](https://github.com/AlterEtGo/AlterXtn/wiki/D%C3%A9finitions-et-sp%C3%A9cifications#autonomous-components) suivants :

* [**Alterxtn\Core**](https://github.com/AlterEtGo/AlterXtn/wiki/Alterxtn%5CCore)
 * **namespace :** `Alterxtn\Core`
 * **responsability :** la mécanique globale CQRS+ES
* [**Alterxtn\FeesCharging**]() :
  * **namespace :** `Alterxtn\Operations\RevenueMangement\FeesCharging`
 * **responsability :** facturation des projets honoraires
* [**Alterxtn\RessourcesCatalog**]() :
  * **namespace :** `Alterxtn\Operations\Catalogs\RessourcesCatalog`
 * **responsability :** gestion des ressources disponibles sur projet honoraire
* [**Alterxtn\ContractCatalog**]() :
  * **namespace :** `Alterxtn\Operations\Catalogs\ContractsCatalog`
 * **responsability :** gestion des informations verbeuses d'un contrat
