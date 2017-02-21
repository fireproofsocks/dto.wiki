# String

```php
<?php
use Dto\Dto;

$schema = [
    'type' => 'string'
];

$dto = new Dto(null, $schema);

?>
```
## maxLength

A string instance is valid against this keyword if its length is less than, or equal to, the value of this keyword.

```php
$schema = [
    'type' => 'string',
    'maxLength' => 3
];

$dto = new Dto(null, $schema);

$dto->hydrate('abc'); // Ok, no problem
$dto->hydrate('abcd'); // BOOM: Exception thrown
```

## minLength

When "minLength" is defined, a string must be at least this long.  As with numbers and integers, you need to be 
careful when you instantiate a DTO when this is defined: you must pass a string to the constructor or you must 
provide a plausible default.

```php
$schema = [
    'type' => 'string',
    'minLength' => 3,
    'default' => 'a plausible default'
];

$dto = new Dto(null, $schema); // no problem: value provided by default
print $dto->toScalar(); // a plausible default

$dto->hydrate('no'); // BOOM: Exception thrown
```

## pattern

Use the pattern keyword to use regex matching on your values.  For example, you can define a pattern for US phone 
numbers:

```php
$schema = [
    'type' => 'string',
    'pattern' => '^[0-9]{3}-[0-9]{3}-[0-9]{4}$'
];

$dto = new Dto('888-555-1212', $schema); // Ok

$dto->hydrate('555-1212'); // BOOM: Exception thrown
```

## format

Strings can use a special "format" keyword to indicate standard string formats.

- email
- date-time
- ipv4
- ipv6
- hostname
- uri
- uriref