# Number

Numbers are floats and may include decimal points.

```php
<?php
use Dto\Dto;

$schema = [
    'type' => 'number'
];

$dto = new Dto(42.33, $schema);

print $dto->toScalar(); // 42.33
?>
```

## multipleOf

A numeric instance is only valid if division by this keyword's value results in an integer.

```php
<?php
$schema = [
    'type' => 'number',
    'multipleOf' => 3
];

$dto = new Dto(null, $schema);

$dto->hydrate(12); // validates
$dto->hydrate(13); // BOOM: Exception thrown!
?>
```

## maximum

Set the "maximum" to the highest number allowed in your DTO. 

```php
$schema = [
    'type' => 'number',
    'maximum' => 100.01
];

$dto = new Dto(null, $schema);

$dto->hydrate(89); // No problem
$dto->hydrate(100.01); // No problem
$dto->hydrate(100.02); // BOOM: Exception thrown!
```

## exclusiveMaximum

If you want your DTO to allow anything up to but _not_ including the maximum, you can set the "exclusiveMaximum" to 
true.

```php
$schema = [
    'type' => 'number',
    'maximum' => 100.00,
    'exclusiveMaximum' => true
];

$dto = new Dto(null, $schema);
$dto->hydrate(99.99); // no problem
$dto->hydrate(100.00); // BOOM: Exception thrown
```

## minimum

Set the "minimum" to the smallest number allowed in your DTO.  Be careful when you instantiate a DTO with this 
keyword because the constructor will assume a zero value if you don't provide a value (either as the first argument 
or via the "default" value).

```php
$schema = [
    'type' => 'number',
    'minimum' => 18.3
];

// No problem!
$dto = new Dto(18.3, $schema);

// Uh oh: null is type-cast to zero, and that doesn't validate!
// Exception thrown!
$dto = new Dto(null, $schema);
```

```php
$schema = [
    'type' => 'number',
    'minimum' => 18.3
];

$dto = new Dto(100, $schema); // Ok
$dto->hydrate(20);  // No problem
$dto->hydrate(18.2); // BOOM: Exception thrown
```


## exclusiveMinimum

If you want your DTO to allow anything down to but _not_ including the minimum, you can set the "exclusiveMinimum" to 
true.  This can be useful for something like "price" where you want the value to be something greater than (but not 
equal to) zero.

```php
$schema = [
    'type' => 'number',
    'minimum' => 0.00,
    'exclusiveMinimum' => true
];

// BOOM: this throws an Exception because null is type-cast to zero!
$dto = new Dto(null, $schema);

$dto = new Dto(0.05, $schema);  // Ok
```