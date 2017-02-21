# Getting Started: Scalars

Scalars are probably the most overlooked data type because they are not as interesting as objects and 
arrays, but understanding scalars should complete your understanding of how DTOs store data and how JSON Schema 
describes _all_ aspects of it.  In other words, each node of a DTO is a DTO.  A JSON Schema can contain other JSON 
Schemas.  Understanding scalars will help cement your understanding of this hierarchical/recursive relationship.

As before, a loosely-typed language like PHP has limitations when it comes to working with data.

```php
$x = 'some string';
// Nothing stops us from doing this:
$x = ['is', 'now', 'an', 'array'];
// or
$x = new SomeObject();
```

## Using DTOs to define a Scalar

We can set the "type" parameter in our schema to "string" to limit our DTO to hold only strings.  See [Data Types]
(Data_Types.md) for all supported data types.

```php
<?php
use Dto\Dto;

$schema = [
    'type' => 'string'
];

$dto = new Dto('some string', $schema);

print $dto; // some string
// or, more verbosely
print $dto->toScalar(); // some string
?>
```

And now, our DTO will not just let any data in.  It will type-cast the values -- we can use the `hydrate()` method to
change the stored value.

```php
$dto->hydrate(123);

var_dump($dto->toScalar()); // string(3) "123"
```

## Scalars as Part of an Object

Often, your scalars will be used within a composite data structure (an array or an object).

```php
<?php
use Dto\Dto;

$schema = [
    'type' => 'object',
    'properties' => [
        'x' => ['type' => 'string'],
        'y' => ['type' => 'integer'],
    ]
];

$dto = new Dto(null, $schema);

$dto->x = 'a string';
$dto->y = 456;

print $dto->x->toScalar(); // a string
// or
print $dto->y; // 456
?>
```


For more information on other [data types](Data_Types.md), see which options are available to you for each. 