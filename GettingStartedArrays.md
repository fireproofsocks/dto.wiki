# Getting Started: Arrays

## Limitations of Plain old PHP Arrays

You want to store a list of strings in PHP?  You could use an array: 

```php
<?php
$array = ['ape', 'bat', 'cat'];
?>
```

But nothing is preventing you from doing weird things like suddenly making it into an associative array (aka an object):
 
```php
<?php
$array['whaaat'] = 'All your array are belong to us!';
?>
```

Likewise, there's nothing preventing you from pushing non-strings onto our array:

```php
<?php
$array[] = 42.3; // a float?
$array[] = ['and', 'now', 'an', 'array?'];
?>
```

## Define a DTO as an Array of Strings

To make our DTO store an array, we set the "type" to "array".  Furthermore, we can restrict the items we want to 
store to be only string values, we can define a schema for "items".

```php
<?php
use Dto\Dto;

class MyArrayOfStringsDto
{
    protected $schema = [
        'type' => 'array',
        'items' => ['type' => 'string']
    ];
}

```

Or you can get the same effect by injecting the schema into the Dto constructor:
```php
<?php
use Dto\Dto;

$data = ['ape', 'bat', 'cat'];

$schema = [
    'type' => 'array',
    'items' => ['type' => 'string']
];

$dto = new Dto($data, $schema);
?>
```

Now our DTO only allows string values.  Other data types are type-cast to strings:

```php
<?php
$dto[] = 123;
$dto[] = true;

var_dump($dto->toArray());

/*
array(2) {
    [0]=> string(3) "123"
    [1]=> string(1) "1"
}
 */
?>
```

And furthermore, we can no longer treat the data as an object: we cannot set arbitrary properties on it. 

```php
<?php
$dto->whaaat = 'Nice try.';
// Exception is thrown!
// Dto\Exceptions\InvalidDataTypeException: Properties cannot be set on arrays.
?>
```

## Array of DTOs

It is fairly common to have an array other DTOs.  Imagine an item defined by the `MyItemDto` class and an array of these items defined by the `MyArrayDto` class:

```php
<?php
namespace MyApp;

class MyItemDto extends \Dto\Dto
{
    protected $schema = [
        'type' => 'object',
        'properties' => [
           'name' => ['type' => 'string']
       ]
    ];
}

```
and the array that will contain them:
```php
<?php
namespace MyApp;

class MyArrayDto extends \Dto\Dto
{
    protected $schema = [
        'type' => 'array',
        'items' => [
           '$ref' => 'MyApp\ItemDto'
       ]
    ];
}
```




## See Also

See the [Result Set](ResultSet) page for an example of defining an array of other DTOs.

See the [Array](Array) page for more options for working with arrays, including how to limit the number of items they can 
store.


## Next: Scalars

[Getting Started: Scalars](GettingStartedScalars)