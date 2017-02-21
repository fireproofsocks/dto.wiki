# Arrays vs. Objects

When working with DTOs, we need to confront PHP's implementation of arrays (or more specifically, its lack thereof). 
When JSON Schema (or Javascript in general) refers to an object, it is referring to a data structure with keys and 
values.  In PHP, however, such a data structure might be an object or an associative array.  
 
In Javascript, an array is an ordered list.  PHP, however, does not support true arrays -- instead it uses 
objects with numeric keys, and some workarounds are required to work around this limitation.
 
DTOs stick to Javascript's nomenclature and DTOs will enforce the proper restrictions so that data can be properly 
represented as JSON data.  How you interact with with a DTO depends on what kind of data it is storing.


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
*/

// Use array notation
print $vocab[2]; // prints bifurcate
```

The output is in JSON to highlight the fact that square bracket notation is used -- all keys are stripped from the array.  We would get the exact same result, even if we had tried to pass our DTO with keys in our array:

```
$vocab = new VocabularyDto([
    's' => 'syzygy',
    'p' => 'portent',
    'b' => 'bifurcate'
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


## Objects

A.k.a. associative arrays.  Although PHP doesn't have a language construct that distinguishes a hash from an array (unlike Javascript with its `[]` vs `{}` symbols), the DTO classes do allow for this distinction by defining the "type" of the index.  

Usually, it will be immediately obvious from your data template whether or not a particular node is intended as a hash because it will have keys and default data.  Hash members can be accessed via object or array notation

```
class PersonDto extends \Dto\Dto
{
    protected $template = [
        'name' => '',
        'address' => [
            'city' => '',
            'state' => ''
        ]
    ];

}

$person = new PersonDto();

$person->address->city = 'Somewhereville';
$person['address']['state'] = 'XX';
```

Hash nodes inside your template data are treated internally as another DTO instance.  Consider the placement of the `toArray()` method:

```
$person = new PersonDto();

$person->address->city = 'Somewhereville';
$person['address']['state'] = 'XX';

print_r($person->address->toArray());

/*
Outputs:
Array
(
    [city] => Somewhereville
    [state] => XX
)
*/
```

If you need to arbitrarily add keys to your hash, consider using the [Ambiguous](Ambiguous) attribute in your definition.

## DTOs

DTOs are can take the place of either hashes or arrays: use type=dto in your meta definitions.

```
  protected $meta = [
        'phone' => [
            'type' => 'dto',
            'class' => 'MyProject\Dto\PhoneDto',
        ]
    ];

```

See [Child DTOs](Child_DTOs) for more examples of referencing other DTOs in a DTO schema.