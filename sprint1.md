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
[*A lire également, la doc UuidFactoryInterface de ramsey/uuid*](http://docs.benramsey.com/ramsey-uuid/3.0/class-Ramsey.Uuid.UuidFactoryInterface.html)

> Tous les aggregats disposeront d'un valueObjet qui étendra l'implémentation abstraite de `AggregateRootId`.
> Ex. `ÈmployeeId extends AggregateRootId`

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
      public function commit(IDomainEvents $events);
      public function getAggregateHistoryFor(IdentifiesAggregate $id);
    }

### AggregateRepository

**créer l' `interface IAggregateRepository` et son implémentation abstraite `AggregateRepository` qui sera déclaré comme service, avec constructor injection du  `DoctrineORMEventStore` 

    interface IAggregateRepository
    {
      public function commit(IDomainEvents $events);
      public function getAggregateHistoryFor(IdentifiesAggregate $id);
    }

