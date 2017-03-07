# oneOf

The "oneOf" keyword offers some advanced functionality.  It is similar to the [Enum](Enum) keyword, but instead of 
matching against pre-defined _values_, validation requires that the value match against **one** (and only one) schema
from a list of _schemas_.  Compare to the [anyOf](anyOf) validation which doesn't restrict the matches to only one.

Consider this simple example where we want an integer that is greater than 5 OR less than 10, _but not both_.
 
```php
<?php
class MyInteger extends Dto\Dto
{
    protected $schema = [
      'oneOf' => [
          [
              'type' => 'integer',
              'minimum' => 5
          ],
          [
              'type' => 'integer',
              'maximum' => 10
          ]
      ]
  ];
}
```

Here's how it looks in practice:

```php
<?php
$integer = new MyInteger(12); // Ok

$integer = new MyInteger(7); // BOOM: Exception!
```