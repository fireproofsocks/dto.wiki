# Data Types

JSON Schema (and the DTOs based on it) support 7 primitive data types:

**Type** | **Description** | **JSON Example** 
--------- | ------------- | -------------
[null](Null) | A null value | `null`
[boolean](Boolean) | A true or false value | `true`
[string](String) | Any string value | `"Bathtub"`
[integer](Integer) | Any whole number without decimals | `42`
[number](Number) | any number, including decimals | `42.5`
[array](Array) | an ordered list of items | `["a", "b", "c"]`
[object](Object) | a hash/associative-array with keys and values | `{"a": "apple", "b":"boy"}`
 
The `array` and `object` types are "composite" types: i.e. they are containers for data of other types.

## Declaring Type

In your DTO's `schema` definition, the "type" parameter is the most important: it determines what your DTO can store.  
Usually, your DTO will declare itself as being of a single type, e.g.

```php
<?php
class MyDto extends \Dto\Dto
{
    protected $schema = [
        'type' => 'object'
    ];
}
?>
```

However, the trick is that your DTO can define an _array_ of acceptable types:

```php
<?php
class MyDto extends \Dto\Dto
{
    protected $schema = [
        'type' => ['string', 'null']
    ];
}
?>
```

Often this is done to create nullable properties.  See the page on [Null Values](Null) for more information.
