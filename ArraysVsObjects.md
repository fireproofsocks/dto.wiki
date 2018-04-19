# Arrays vs. Objects

When working with DTOs, we need to confront PHP's implementation of arrays (or more specifically, its lack thereof). 
When JSON Schema (or Javascript in general) refers to an object, it is referring to a data structure with keys and 
values.  In PHP, however, such a data structure might be an object or an associative array.  
 
In Javascript, an array is an ordered list.  PHP, however, does not support true arrays -- instead it uses 
objects with numeric keys, and some workarounds are required to work around this limitation.
 
DTOs stick to Javascript's nomenclature and DTOs will enforce the proper restrictions so that data can be properly 
represented as JSON data.  How you interact with with a DTO depends on what kind of data it is storing.

**The takeaway: whenever possible, you should access arrays using array notation and objects using object notation.**

## Cosmetic Output

When you use the DTO's output methods `toArray()` or `toObject()`, you are viewing the data in a 
PHP-specific way: either in array notation or in object notation.  Because PHP does not have true arrays, the 
distinction here is merely cosmetic -- it's a "view" of the data.  `toJson()` gives a more "honest" window into how the data is actually stored.  


## Defining an Array

Any node in your DTO definition can describe an array, including the root node.  Here is an example of an array of 
strings:

```php
<?php 
class VocabularyDto extends \Dto\Dto
{
    protected $schema = [
        'type' => 'array',
        'items' => [
            'type' => 'string'
        ]
    ];
}

$vocab = new VocabularyDto();

$vocab[] = 'syzygy';
$vocab[] = 'portent';
$vocab[] = 'bifurcate';

print $vocab->toJson(true);

/*
Outputs:
[
    "syzygy",
    "portent",
    "bifurcate"
]
// There are no keys! It's a REAL array!
*/

// Use array notation
print $vocab[2]; // prints bifurcate
```

The output is in JSON to highlight the fact that square bracket notation is used -- all keys are stripped from the array.  We would get the exact same result, even if we had tried to pass our DTO with keys in our array:

```
$vocab = new VocabularyDto([
    's' => 'syzygy',
    'p' => 'portent',
    123 => 'bifurcate'
]);

/*
Outputs:
[
    "syzygy",
    "portent",
    "bifurcate"
]
*/
```


## Referencing Array Indexes

Following the PHP convention (to a point), a DTO allows you to edit a specific spot in an array by referencing its index (zero-based). 

```
$bytes = new BytesDto();
$bytes[] = true;
$bytes[] = true;
$bytes[] = false;
$bytes[] = true;

$bytes[0] = false;
$bytes->{2} = true; // accessing an integer index using object notation

print $bytes->toJson(true);

/*
Outputs:
[
    false,
    true,
    true,
    true
]
*/
```

The DTO does not allow you to create or edit indexes that do not exist.  An `InvalidLocationException` will be thrown if you try to modify array locations which do not exist.

```
$bytes = new BytesDto();
$bytes[] = true;
$bytes[] = true;
$bytes[] = false;


$bytes[999] = false; // PHP Fatal error:  Uncaught exception 'Dto\Exceptions\InvalidLocationException' 
```

If you need to arbitrarily add keys to your object, look into [Ambiguous Objects](Ambiguous).
