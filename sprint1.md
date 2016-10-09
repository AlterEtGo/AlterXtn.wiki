# Prérequis : 

* Installer la librairie [ramsey/uuid](https://github.com/ramsey/uuid)

#Alterxtn\Core 

## AggregatesId

Créer l' `interface IdentifiesAggregate` et son implémentation abstraite `AggregateRootId extends ramsey/uuid`

    interface IdentifiesAggregate
    
    public static function fromString($string);
    public function __toString();
    public function equals(IdentifiesAggregate $other);
    public static function generate();

la fonction `generate()` s'appuiera sur `Uuid::uuid4()` de [ramsey/uuid](https://github.com/ramsey/uuid)

> Tous les aggregats disposeront d'un valueObjet qui étendra l'implémentation abstraite de `AggregateRootId`.
> Ex. `ÈmployeeId extends AggregateRootId`

Plus d'infos avec exemples [**ici**](http://buttercup-php.github.io/protects/01-IdentifiesAggregate.html)




