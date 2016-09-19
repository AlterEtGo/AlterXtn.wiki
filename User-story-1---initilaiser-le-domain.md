
> *Tout le code source présent dans ce document n'est que du pseudo-code et en aucun cas une spécification technique. Il est à considérer comme l'expression schématisée du besoin fonctionnel.* 

#User Story 1 - initialiser le Domain

##En tant qu'administrateur technique, je dois pouvoir ordonner au DomainModel de s'initialiser.

###`InitializeDomainModelCommand `

    IntializeDomainModelCommand (array $president, array $OperationalBusinessUnits, array $HumanRessourcesDirector = null, array $FinancesDirector)

Détails des éléments de la commande :
    
    $president = array	("lastname" =>	 	,
    					"firstname" =>		,
    					"employeeId"=>		,
    						"user"		=> array(),
    					)
    
    
    $operationalBusinessUnits = array(	"name"				=>	,
    									"baseColor"			=>	,
    									"BU_President"		=>	array $BU_President,
    									"businessUnitId"	=>	)
    
    
    	$president <=> $HumanRessourcesDirector <=>  $FinancesDirector <=> $BU_President

## From Command to Event

#### Autonomous component

Cette commande doit être traité par un aggrégat du composant autonome `./AlterEtGoGroup/Catalogs/BusinessUnits/BusinessUnitAutonomousComponents`

#### Command Handler

Le commandHandler refusera la command si la command est incomplète ou malformée.

> **ce point étant vrai pour tous les commandHanders, il ne sera pas répété dans les autres documents.**

#### Aggregate

#####L'aggrégat refusera la command si :

- le Domain Model a déjà été initialisé

##### Si l'aggregate accepte la commande :

Un évènement `DomainModelInitialized(array $president, array $OperationalBusinessUnits, array $HumanRessourcesDirector = null, array $FinancesDirector)` sera émis.

    
## Processing and denormalizing the event   

#### Process Managers

L'évènement `DomainModelInitialized` sera intercepté par les process managers des composants autonomes suivants :

- ./DomainModel/AlterEtGoGroup/HumanRessources/EmployeesCatalog/EmployeesCatalogComponent
- ./DomainModel/AlterEtGoGroup/HumanRessources/HRManagement/HRManagementComponent

#### Denormalizers and Read model

Seront projetés :

- Le document Users nécessaire à l'authentification des utilisateurs sur la UI
- Le document BusinessUnit nécessaire à la mise en oeuvre du main template sur la UI


##UI

La commande n'a pas à être envoyé par la UI.



