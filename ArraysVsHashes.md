# Arrays vs. Hashes

PHP's array implementation is not the same as in many other languages: in PHP, arrays are associative arrays (i.e. hashes) with consecutive integer keys.  `print_r()` illuminates this fundamental reality:

```
$x = ['a', 'b', 'c'];
print_r($x);

// Outputs:
Array
(
    [0] => a
    [1] => b
    [2] => c
)
```

This can be a problem when you are trying to create JSON responses because Javascript _does_ support true arrays.  The DTO class helps "remove the warts" and enforce a distinction between a true array (where there shouldn't be a key) and a hash.  This helps to avoid problems anywhere downstream that might need to parse the JSON that the DTO generates.

## Defining an Array

Any node in your DTO definition can desribe an array, including the root node.  Here is an example of an array of strings:

```
class VocabularyDto extends \Dto\Dto
{
    protected $template = [
    ];

    protected $meta = [
        '.' => [
            'type' => 'array',
            'values' => ['type' => 'string'],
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

## Filtering Array Values

You can restrict the values allowed inside your array.  In this example, only booleans are allowed, so all incoming values will be converted to their boolean equivalents.  The output is shown in JSON for clarity.

```
class BytesDto extends \Dto\Dto
{
    protected $template = [];

    protected $meta = [
        '.' => [
            'type' => 'array',
            'values' => ['type' => 'boolean'],
        ]
    ];
}

$bytes = new BytesDto();
$bytes[] = 'Truthy Value';
$bytes[] = 1;
$bytes[] = 0;
$bytes[] = true;

print $bytes->toJson(true);

/*
Outputs:
[
    true,
    true,
    false,
    true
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


## Hashes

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