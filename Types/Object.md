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
using a regular expression.  This keyword allows for some advanced schemas where you can use regular expressions to associate keys to specific sub-schemas.  

```
class Example extends Dto
{
    protected $schema = [
        'type' => 'object',
        'properties' => [
            'description' => ['type' => 'string'],
            'map' => [
                'type' => 'object',
                // Maps x_id to y_id (both integers)
                'patternProperties' => [
                    '\d' => [
                        'type' => 'integer'
                    ]
                ],
                'additionalProperties' => false
            ]
        ],
        'default' => [
            'description' => '',
            'map' => []
        ]
    ];
}
```
Now your object will allow only integer keys inside its "map".  Trying to set string keys will cause an exception to be thrown.  Remember: any time you rely on nested objects it's a good idea to include a starting value in the DTO's `default` definition so that key exists.

```php
$dto = new Example();
$dto->map->{4} = 34;
$dto->map->{7} = 12;
// InvalidKeyException: Key not allowed by "properties", "patternProperties", or "additionalProperties": foo
$dto->map->foo = 'bar'; 
```

See [this page](https://spacetelescope.github.io/understanding-json-schema/reference/object.html) for some examples of how this can be used.

## required

Use this keyword to list an array of properties that your object must have.  

> **BE CAREFUL:** if your DTO has required properties, you must either provide sensible defaults using the `default` keyword or you must always instantiate your objects with the required fields included.
