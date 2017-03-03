# Object

- type: object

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

## Methods

DTOs have a few methods that are useful for Objects:

- `forget($index)` -- unsets a value from the given key
- `exists($index)` -- checks if the given key exists

---------------

## minProperties

## maxProperties

## additionalProperties

## patternProperties

## required
