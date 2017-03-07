# Object

An object is a data instance with properties representing keys and values.  Without any other restrictions, an object
can have any properties and any type of values.

```php
<?php 
class MyObject
{
    protected $schema = [
        'type' => 'object',
        'properties' => [
        
        ]
    ];
}
?>
```
---------------

## API Methods

DTOs have a few methods that are useful for Objects:

- `forget($index)` -- unsets a value from the given key
- `exists($index)` -- checks if the given key exists

---------------

## minProperties

Use this keyword if your object must have a minimum number of properties.

## maxProperties

Use this keyword if your object is limited to having a maximum number of properties.

## additionalProperties

The "additionalProperties" keyword allows you to define whether or not your object can be expanded beyond the 
pre-defined properties, or if additional properties must be restricted to a certain type of data.

## patternProperties

Use this keyword if you don't know all possible properties ahead of time and you need to restrict the properties 
using a regular expression.

## required

Use this keyword to list an array of properties that your object must have.
