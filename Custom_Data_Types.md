# Custom Data Types

In addition to making use of the native [Data Types](Data_Types) offered by the `Dto` class, you can define your own custom data types.  Think of these as custom field types to extend the standard fare of string, integer, boolean, or float field types.

A custom data type is a good way to enforce a consistent format or validation rules to be used by multiple fields across multiple DTOs.  Each location (or "field") in your DTO contains only *one* value.  If that value is an array or a hash, then you should consider defining another DTO to describe that part of your DTO and reference it as a [Child DTO].  Custom Data Types are best suited for single values (i.e. scalars).

Defining a custom data type means that you must define a [Custom Mutator Method](Custom_Mutators).  A good place for these methods could be in a shared base class or in a [trait](http://php.net/manual/en/language.oop5.traits.php).  The only requirement is that your DTO object can access a member function of its class that corresponds to the type name. 