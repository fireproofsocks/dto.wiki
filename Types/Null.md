# Null

Although it may seem boring and inconsequential, understanding the `null` data is critical to understanding how DTOs 
work.  As programmers, we understand the concept of variables and the concept of typed variables, for example, that 
`$x` holds an integer or that `$y` holds a string.  In the same way, a variable can be typed to hold a `null` value. 
 A string variable might hold a word like "cat" and an integer variable can hold any whole number.  Likewise, a null 
 variable is restricted in what it can hold: it can hold only a null value.  
 
 In JSON Schema parlance, we would describe such a variable like this:
 
 ```javascript
{
    "type": "null"
}
```

In our DTOs, that might look like this:

```php
<?php
class MyNull extends \Dto\Dto
{
    protected $schema = [
        'type' => 'null'
    ];
}
?>
```

So that we might interact with it like this:

```php
$myNull = new MyNull(null);
var_dump($myNull->toScalar()); // NULL
// Do you want to store something else?
$myNull->hydrate('surprise!');
// Too bad.  All input is type-cast to null
var_dump($myNull->toScalar()); // NULL

```

There is some debate about whether or not a `null` value is a scalar -- PHP's [is_scalar()](http://www.php.net/manual/en/function.is-scalar.php) 
will return false for null values.  But for our intents and purposes, a null value is not a composite data type like 
an array or object, so it falls into the characterization of "scalar" in that it stores a single value.


## Nullable Values

In practice, a property usually doesn't use a type of null by itself.  More frequently, we need to mark a property as
_nullable_.  We are probably familiar with database columns that allow for null values.  Likewise, in our DTO schema, 
we can declare an array of types that a given property can hold.
 
### Nullable String

```php
<?php
class MyString extends \Dto\Dto
{
 protected $schema = [
     'type' => ['string', 'null']
 ];
}
?>
```

Now our DTO can hold either a string or a null value:

```php
$dto = new MyString('hello');

var_dump($myNull->toScalar()); // 'hello'

$dto->hydrate(null);

var_dump($myNull->toScalar()); // NULL
```
 
Note that we must use the `hydrate()` method to set our DTO to scalar values.
 
 
### Nullable Property
 
Remember that each property in an object is described by a nested JSON Schema, so we can just as easily make a 
 property nullable.  For example, if we wish to describe a person who always has a name, but may not have an email 
 address, we would make the "email" property nullable by declaring its "type" as an array `['string', 'null']`: 
 
```php
<?php
class Person extends \Dto\Dto
{
  protected $schema = [
      'type' => 'object',
      'properties' => [
          'name' => ['type' => 'string'],
          'email' => ['type' => ['string', 'null']],
       ]
      
  ];
}
?>
```
  
Interacting with objects requires the arrow notation:
  
```php
$person = new Person();
$person->name = 'Lars';
$person->email = 'lars@test.com';

print_r($person->toArray());

// Outputs:
Array
(
    [name] => Lars
    [email] => lars@test.com
)

// Then, later:
$person->email = null;

print_r($person->toArray());

// Outputs:
Array
(
    [name] => Lars
    [email] =>
)

// Looking more closely, we see that the email property is a literal null
var_dump($person->email->toScalar()); // NULL 
```

If our schema had only allowed for strings for our email property, like this:

```php
    // ...
    'email' => ['type' => 'string'],
    // ...
```

Then setting the property to a null value would have been type-cast to a string.

```php
// Looking more closely, we see an empty string, not a null
var_dump($person->email->toScalar()); // string(0) "" 
```

[Type Casting](TypeCasting) only kicks in when a schema defines a single type.