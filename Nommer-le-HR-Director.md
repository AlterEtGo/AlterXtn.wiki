
> *Tout le code source présent dans ce document n'est que du pseudo-code et en aucun cas une spécification technique. Il est à considérer comme l'expression schématisée du besoin fonctionnel.* 

#User Story 2 - nommer le HR Director

##En tant que Président du Groupe Alter&Go, je dois pouvoir nommer un nouveau HR Director

###`PresidentNominateNewHRDirectorCommand `

`NominateNewHRDirectorCommand($employeeId, $array employeesVerboseDetails = null)`


## From Command to Event

#### Autonomous component

Cette commande doit être traité par un aggrégat du composant autonome `./AlterEtGoGroup/HumanRessources/EmployeesCatalog/EmployeesCatalogComponent`


#### Aggregate

#####L'aggrégat refusera la command si :

- le HR Director a quitté la société
- si le Commander n'est pas le président

#####L'aggrégat by-passera la command si :

- le HR Director nommé est déjà en place

##### Si l'aggregate accepte la commande :

Un évènement `PresidentNominatedNewHRDirector(array $eventDetails)` sera émis.

    
## Processing and denormalizing the event   

#### Process Managers

L'évènement `DomainModelInitialized` sera intercepté par les process managers des composants autonomes suivants :

- ./DomainModel/AlterEtGoGroup/HumanRessources/Leaves/LeavesComponent
- ./DomainModel/AlterEtGoGroup/HumanRessources/Evaluations/EvaluationsComponent

#### Denormalizers and Read model

*Pas de sujets sur le moment*


##UI

*à travailler ensemble*



