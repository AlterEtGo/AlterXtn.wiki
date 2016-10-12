## L'API est composée des [autonomous components](https://github.com/AlterEtGo/AlterXtn/wiki/D%C3%A9finitions-et-sp%C3%A9cifications#autonomous-components) suivants :

* [**Alterxtn\Core**](https://github.com/AlterEtGo/AlterXtn/wiki/Alterxtn%5CCore)
 * **namespace :** `Alterxtn\Core\CoreComponent`
 * **responsability :** la mécanique globale CQRS+ES
* [**Alterxtn\FeesChargingComponent**](https://github.com/AlterEtGo/AlterXtn/wiki/FeesChargingComponent) :
  * **namespace :** `Alterxtn\Operations\RevenueMangement\FeesCharging\FeesChargingComponent`
 * **responsability :** facturation des projets honoraires
* [**Alterxtn\RessourcesCatalogComponent**](https://github.com/AlterEtGo/AlterXtn/wiki/RessourcesCatalogComponent) :
  * **namespace :** `Alterxtn\Operations\Catalogs\RessourcesCatalog\RessourceCatalogComponent`
 * **responsability :** gestion des ressources disponibles sur projet honoraire
* [**Alterxtn\ContractCatalogComponent**](https://github.com/AlterEtGo/AlterXtn/wiki/ContractCatalogComponent) :
  * **namespace :** `Alterxtn\Operations\Catalogs\ContractsCatalog\ContractsCatalogComponent`
 * **responsability :** gestion des informations verbeuses d'un contrat
