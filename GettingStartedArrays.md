# Getting Started: Arrays

Storing a list of strings in PHP?  We could use an array: 

```php
<?php
$array = ['ape', 'bat', 'cat'];
?>
```

This, however, has some serious limitations -- nothing is preventing you from doing wierd things like this:
 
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

## Defining an Array Schema for our DTO

To make our DTO store an array, we set the "type" to "array".  Furthermore, we can restrict the items we want to 
store to be only string values, we can define a schema for "items".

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

And furthermore, we can no longer treat the data as an object -- we cannot set arbitrary properties on it. 

```php
<?php
$dto->whaaat = 'Nice try.';
// Exception is thrown!
// Dto\Exceptions\InvalidDataTypeException: Properties cannot be set on arrays.
?>
```

See the [Array](Array) page for more options for working with arrays, including how to limit the number of items they can 
store.


## Next: Scalars

[Getting Started: Scalars](GettingStartedScalars)