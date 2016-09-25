## Equipe API (PHP / Symfony + MySQL ou MongoDB)

- mettre en place [l'infrastructure technique](https://github.com/AlterEtGo/AlterXtn/wiki/D%C3%A9finitions-et-sp%C3%A9cifications#infrastructure-technique)
- traiter la commande [InitializeDomain](https://github.com/AlterEtGo/AlterXtn/wiki/Initialiser-le-Domain-avec-Group-&-Op.-Business-Units)
- traiter la commande [PresidentNominateHRManager](https://github.com/AlterEtGo/AlterXtn/wiki/PresidentNominateHRManager)
- implémenter `AbstractDomainEvent` et `AbstractAggregateRoot`


## Equipe JS ( AngularJS + firebaseDB)

- authentifier les utilisateurs avec firebase
- autoriser les utilisateurs à consulter une page ou voir un bouton avec les [resolved controller](https://github.com/angular-ui/ui-router/wiki#resolve) de [UI-router](https://github.com/angular-ui/ui-router#angularui-router-) par injection de dépendance
- générer des UUID
- signer systématiquement l'envoi d'une commande à l'API par token
- envoyer la commande `PresidentNominateHRManager`
- designer et mocker les données :
	- ContractsList
	- EmployeesList
	- CustomersList
	- PartnersList 



## Equipe HTML CSS 
- ground layout
- view "se connecter"
- view ContractList
- view EmployeesList
- view CustomersList
- view PartnersList
- form NominateHRManager

## Equipe Créa
- Finalisation de la navigation générale proposée en sprint0 avec approche par typologie d'utilisateur
- Proposer des solutions sur Leaves, CRA (compte rendu d'activité, ex. feuille de temps)


## Equipe conception
- validation de l'arborescence des composants autonomes
- modélisation des aggrégats
