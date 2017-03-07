# Type: Array

An array defines a list of elements.  Without further restrictions, an array can store any type of data.

```php
<?php
use Dto\Dto;

$schema = [
    'type' => 'array'
];

$dto = new Dto([], $schema);

$dto[] = 'Anything';
$dto[] = 123;
$dto[] = ['other', 'data', 'types'];

// Get data:
print $dto[0]; // Anything
// or dump it:
print_r($dto->toArray());
?>
```
---------------

## API Methods

DTOs have a few methods that are especially useful for Arrays:

- `append($value)` -- appends a value to the end of an array
- `forget($index)` -- unsets a value from the given $index (or key)
- `exists($index)` -- checks if the given index exists


---------------

## items

Use the "items" property to define a schema for all the items in the array.

```php
<?php
use Dto\Dto;

$schema = [
    'type' => 'array',
    'items' => [
        'type' => 'string',
        'maxLength' => 8
    ]
];

$dto = new Dto([], $schema);

$dto[] = 'only';
$dto[] = 'short';
$dto[] = 'strings';
$dto[] = 'allowed';

?>
```

### Example: Tuple

A [tuple](https://en.wikipedia.org/wiki/Tuple) is a finite ordered list of elements.  They are useful when you need 
store a specific type of data in specific spots of the array.  For example, if the first element of the array must be
 a string, the second must be an integer, the third a boolean -- a tuple can describe data structured in this way.

Some languages (e.g. Python) support tuples; JSON Schema supports tuples, and so does a DTO.  The trick here is 
that the "items" property can hold either a single schema, _or an array of schemas._  When you provide an array of 
schemas, the first schema is applied to the first element of the array, the second schema applied to the second 
element of the array, and so on.


```php
<?php
use Dto\Dto;

$schema = [
    'type' => 'array',
    'items' => [
        ['type' => 'string'],
        ['type' => 'integer'],
        ['type' => 'boolean'],
    ]
];

$dto = new Dto([], $schema);

$dto[] = 'Main St.';
$dto[] = 123;
$dto[] = true;

?>
```

## additionalItems

This keyword only comes into play when we are working with tuples: it defines the behavior for when the size of the 
array being stored exceedes the number of schemas defined in the "items" keyword.  For example,  if your schema's 
"items" defines 3 schemas, the "additionalItems" describes how to handle the 4th item and onward.


**Value** | **Behavior**
----------|------------
`false` | No additional items are allowed. (Exceptions thrown)
`true` | Any additional items are allowed.
Schema | Additional items must validate against the schema


### Example: additionalItems false

If "additionalItems" is false, as soon as the size of the array exceedes the number of schemas defined, an exception 
will be thrown.

```php
<?php
$schema = [
    'type' => 'array',
    'items' => [
        ['type' => 'string'],
        ['type' => 'integer'],
        ['type' => 'boolean'],
    ],
    'additionalItems' => false
];

$dto = new Dto([], $schema);
$dto[] = 'Main St.';
$dto[] = '123';
$dto[] = true;
$dto[] = 'boom'; // <--- throws \Dto\Exceptions\InvalidIndexException
?>
```

### Example: additionalItems true

When "additionalItems" is set to true, no restrictions apply to the extra items.

```php
<?php
$schema = [
    'type' => 'array',
    'items' => [
        ['type' => 'string'],
        ['type' => 'integer'],
        ['type' => 'boolean'],
    ],
    'additionalItems' => false
];

$dto = new Dto([], $schema);
$dto[] = 'Main St.';
$dto[] = '123';
$dto[] = true;
$dto[] = 'keep going'; 
$dto[] = ['no', 'restrictions']; 
?>
```

### Example: additionalItems schema

When "additionalItems" contains a schema, all additional items will be validated against that schema.  When the 
"type" is a single value (and not an array of types), additional values will be type-cast to the given type.

```php
<?php
$schema = [
    'type' => 'array',
    'items' => [
        ['type' => 'string'],
        ['type' => 'integer'],
    ],
    'additionalItems' => [
        'type' => 'boolean'
    ]
];

$dto = new Dto([], $schema);
$dto[] = 'Weezy';
$dto[] = 565;
$dto[] = true;
$dto[] = false;
$dto[] = 'I get type-cast to boolean';
?>
```


## minItems

This keyword defines how many items the array must have.  When using this keyword, you must always an instantiate 
your DTO with a populated array. 

```php
<?php
$schema = [
    'type' => 'array',
    'minItems' => 3
];

// Uh-oh!  Dto\Exceptions\InvalidArrayValueException thrown
$dto = new Dto([], $schema);
?>
```

```php
$schema = [
    'type' => 'array',
    'minItems' => 3
];
// Good so far
$dto = new Dto(['a', 'b', 'c'], $schema);

// Uh-oh. Dto\Exceptions\InvalidArrayValueException thrown as soon as an item is removed
$dto->forget(0);
```

## maxItems

This keyword defines the maximum size of the array.  You can add items to the array, but an exception will be thrown 
as soon as you overfill the array.

```php
$schema = [
    'type' => 'array',
    'maxItems' => 3
];

$dto = new Dto([], $schema);
$dto[] = 'one';
$dto[] = 'two';
$dto[] = 'three';
$dto[] = 'BOOM';
```


## uniqueItems

If true, entering a non-unique item into the array will cause an exception.

```php
$schema = [
    'type' => 'array',
    'uniqueItems' => true
];

$dto = new Dto([], $schema);
$dto[] = 'one';
$dto[] = 'two';
$dto[] = 'one'; // BOOM!
```