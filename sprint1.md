# Prérequis : 

* Installer la librairie [ramsey/uuid](https://github.com/ramsey/uuid)

#Alterxtn\Core 

## Mettre en place le mécanisme d'identifiation des aggrégats

**Créer l' `interface IdentifiesAggregate` et son implémentation abstraite `AggregateRootId extends ramsey/uuid`**

    interface IdentifiesAggregate
    
    public static function fromString($string);
    public function __toString();
    public function equals(IdentifiesAggregate $other);
    public static function generate();

les fonctions `generate()` et `fromString` s'appuieront sur `Uuid::uuid4()` de [ramsey/uuid](https://github.com/ramsey/uuid)

Je vous recommande chaudement de lire [*la doc UuidFactoryInterface de ramsey/uuid*](http://docs.benramsey.com/ramsey-uuid/3.0/class-Ramsey.Uuid.UuidFactoryInterface.html)

> Tous les aggregats disposeront d'un *valueObject* qui implémentera concrètement l'implémentation abstraite de `AggregateRootId`.
> Ex. `ÈmployeeId extends AggregateRootId`
> Toutefois, hormi étendre l'implémentation abstraite, ces classes seront probablement vides, leur seul intérêt étant de typeHinté les Id.

[**Plus d'infos avec exemples ici**](http://buttercup-php.github.io/protects/01-IdentifiesAggregate.html)
[*A lire également, la doc UuidFactoryInterface de ramsey/uuid*](http://docs.benramsey.com/ramsey-uuid/3.0/class-Ramsey.Uuid.UuidFactoryInterface.html)


## Mettre en place la persistence du Write Model
### Bases de données

Il y a une base de données par autonomous component.

Comme déjà souvent évoqué ensemble, chaque base de données comprendra 2 tables :
* la table Aggregates (#id, UUID, aggregateName, currentVersion)
* la table Events (fk_id_Aggregates, serializedEvent)

### EventStore

**créer l' `interface EventStore` et son implémentation concrète `DoctrineORMEventStore` qui sera déclaré comme service avec constructor injection de DoctrineOrm.

    interface EventStore
    {
      public function commit(IDomainEvent $event);
      public function getAggregateHistoryFor(IdentifiesAggregate $id);
    }

### AggregateRepository

**créer l' `interface IAggregateRepository` et son implémentation abstraite `AggregateRepository` qui sera déclaré comme service, avec constructor injection du  `DoctrineORMEventStore`**

    interface IAggregateRepository
    {
      public function add(IDomainEvents $events);
      
      //@return IAggregateRoot
      public function get(IdentifiesAggregate $id);
    }

**Attention:**
La méthode `public function get(IdentifiesAggregate $id)` appelle en réalité la méthode `public static function reconstituteFrom(AggregateHistory $history)` de l'aggrégat avant de le retourner.

Cette fonction de l'`abstract AggregateRoot`, que je vous ai fourni lors de la création du POC, doit donc être modifiée pour d'abord instancier l'aggrégat avant d'effectuer les `apply($event)`.

Par ailleurs, il faudra également modifier la méthode `apply($event)` de ce meme `abstract AggregateRoot` pour faire ne sorte qu'il skip les évènements pour lesquels il n'existe pas de méthode apply(). On pourra par exemple utiliser method_exists à partir d'une reflexion class.

> Il y a un Repository concret par type d'aggrégat. 

> Nous aurons donc, par exemple, `EmployeeRepository extends AggregateRepository`

### Transactional EventBus

On décorera le `EventBus` en lui injectant le bon repository (par setter injection effectués dans les commandHandlers).
Pour éviter d'avoir à répéter cette partie du code, nous pourrons créer un abstract CommandHandler par composant autonome qui se chargera d'effectuer l'injection.



