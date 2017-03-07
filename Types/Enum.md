# Enum

When you want to limit possible values to a predefined values, you can use the "enum" keyword.  For example, imagine 
a DTO that holds a user's response to a multiple-choice question.  The "enum" value must be an array, and it should 
hold all permissible values.


```php
<?php
use Dto\Dto;
class Selection extends Dto
{
    protected $schema = [
        'enum' => ['A', 'B', 'C', 'D']
    ];
}
```

Keep in mind that if null is not allowed, then you must pass the value to the constructor.

```php
<?php
// Uh oh: InvalidEnumException -- Value not allowed in "enum"
// because the constructor uses null by default.
$selection = new Selection();
```

Instead, pass a value to the constructor:

```php
<?php
$selection = new Selection('C');
```

Or, you could alter your schema so it allows null values:

```php
<?php
use Dto\Dto;
class Selection extends Dto
{
    protected $schema = [
        'enum' => [null, 'A', 'B', 'C', 'D']
    ];
}
```

Then you can instantiate the the DTO with a null value:

```php
<?php
$selection = new Selection();
$selection->hydrate('D');
```

## Advanced

The "enum" values are not limited to scalars: they can be any combination of values - arrays, objects, numbers, etc. 
The important thing is that the values passed to the DTO must match the values defined in the "enum" array _exactly_.
If you need greater flexibility, take a look at the [oneOf](oneOf) keyword and how it can define options.