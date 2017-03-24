# Getting Started

An easy place to start with using DTOs is to use them for a stuctured object in your application.  Let's say you need
to store data about people.  A data record might look like this (JSON):
 
 ```javascript
{
    "first_name": "Mahatma",
    "last_name": "Ghandi",
    "birth_year": 1869
}
```

In PHP, you might store this information as an associative array:

```php
<?php
$array = [
    'first_name' => 'Mahatma',
    'last_name' => 'Ghandi',
    'birth_year' => 1869,
];
?>
```

Or you might store it as a stdClass:

```php
<?php
$obj = new stdClass(); 
$obj->first_name = 'Mahatma';
$obj->last_name = 'Ghandi';
$obj->birth_year = 1869;
?>
```

In either case, your data is leaky.  Nothing is preventing you from doing something like this:

```
$obj->birth_year = 'Whoops, not an integer!';
$obj->twitter_screen_name = 'hey, this property does not belong!';
```

Well, this is a common problem.  Let's look at what a DTO can do for us...

## Adding Data to a DTO

The first argument passed to the Dto constructor is the data that it stores.  Since DTOs can store data of all types,
the constructor can be passed almost anything.

```php
<?php
use Dto\Dto;

// Pass the constructor an associative array:
$array = [
    'first_name' => 'Mahatma',
    'last_name' => 'Ghandi',
    'birth_year' => 1869,
];

$dto = new Dto($array);

// Or pass it an object:
$obj = new \stdClass();
$obj->first_name = 'Mahatma';
$obj->last_name = 'Ghandi';
$obj->birth_year = 1869;

$dto = new Dto($obj);
?>
```

In either case, the DTO stores the same data.

```php
<?php
// Get individual properties:
print $dto->first_name; // Mahatma
print $dto->last_name; // Ghandi
print $dto->birth_year; // 1869

// Or output the entire contents:
print_r($dto->toArray());

// Outputs:
Array
(
    [first_name] => Mahatma
    [last_name] => Ghandi
    [birth_year] => 1869
)
?>
```

At this point, however, we're not any better off that using a simple associative array or stdClass object:

```
$dto->birth_year = 'I can still write non-integers here';
$dto->twitter_screen_name = 'Or add new properties where-ever I want';
```

What to do?  You might create a PHP class to store your person data with appropriate getters and setters.  That 
works, but it is laborious.
But what if you could describe your class in a way that was easy to re-use and easy to share between languages?  That's where 
[JSON Schema](http://json-schema.org/) comes in: it provides a thorough way to describe the structure and type of an 
object. 

Let's define a schema for our DTO object that defines what it is and what it can store.



## Add a Schema to Define your Data

In the below example, we describe an object with properties for "first_name", "last_name", and "birth_year"  -- 2 
strings and an integer.  Pay close attention to the syntax of the `$schema`.  We are going to use the `type` 
parameter to define a [data type](Data_Types) and then we can use the `properties` object to define a list of 
properties that the object can have.

```php
<?php
use Dto\Dto;

$data = [
    'first_name' => 'Mahatma',
    'last_name' => 'Ghandi',
    'birth_year' => 1869,
];

$schema = [
    'type' => 'object',
    'properties' => [
        'first_name' => ['type' => 'string'],
        'last_name' => ['type' => 'string'],
        'birth_year' => ['type' => 'integer'],
    ]
];


$dto = new Dto($data, $schema);

?>
```


As before, `print_r($dto->toArray())` in this case would output:

```php
Array
(
    [first_name] => Mahatma
    [last_name] => Ghandi
    [birth_year] => 1869
)
```

"So what?" you might say -- so far this looks exactly like a stdClass object.  But let's look a bit more closely.  
What happens when we attempt to write nonsense data to our object?

```
$dto->birth_year = 'I can still write non-integers here';
$dto->twitter_screen_name = 'Or add new properties where-ever I want';

print_r($dto->toArray());

// Output
Array
(
    [first_name] => Mahatma
    [last_name] => Ghandi
    [birth_year] => 0
    [twitter_screen_name] => Or add new properties where-ever I want
)
```

The `birth_year` field no longer allows strings.  It type-cast its value to an integer (most strings convert to `0`).
With a little more refining we can lock down our object exactly the way we want it.
  

## Refining our DTO Schema

We can add a few more details to our `$schema` and make it really represent what we want.  We can set the 
`additionalProperties` value to false, and we can list field names in the `required` array:


```php
<?php
use Dto\Dto;

$data = [
    'first_name' => 'Mahatma',
    'last_name' => 'Ghandi',
    'birth_year' => 1869,
];

$schema = [
    'type' => 'object',
    'properties' => [
        'first_name' => ['type' => 'string'],
        'last_name' => ['type' => 'string'],
        'birth_year' => ['type' => 'integer'],
    ],
    'additionalProperties' => false,
    'required' => ['first_name', 'last_name', 'birth_year']
];


$dto = new Dto($data, $schema);

?>
```

Now what happens when we try to add an extra parameter?

```
$dto->twitter_screen_name = 'Or add new properties where-ever I want';

// Dto\Exceptions\InvalidKeyException: 
// Key not allowed by "properties", "patternProperties", or "additionalProperties": twitter_screen_name
```

Aha!  Now we can't add any old random property to the object.  You can go even further to allow some properties and 
disallow others -- see the [Object](Object) page for more details.

What effect does the `required` array have?  It means we need to pass all required fields to the constructor. 

```php
<?php

// Throws an Exception:
// Dto\Exceptions\InvalidObjectValueException:
// Object is missing required value: birth_year 
$dto = new Dto(['first_name' => 'John','last_name' => 'Doe'], $schema);
?>
```

So now we can control what our object allows.  What next?

## Default Values

You can define default values for your DTOs -- default values can make the "required" restrictions more workable.
 
```php
<?php 

use Dto\Dto;

$data = [
    'first_name' => 'New',
    'last_name' => 'Guy',
];

$schema = [
    'type' => 'object',
    'properties' => [
        'first_name' => ['type' => 'string'],
        'last_name' => ['type' => 'string'],
        'birth_year' => ['type' => 'integer'],
    ],
    'additionalProperties' => false,
    'required' => ['first_name', 'last_name', 'birth_year'],
    'default' => [
        'birth_year' => 2017,
    ]
];


$dto = new Dto($data, $schema);

?>
```
In the above example, the `birth_year` parameter is provided a default value, so you don't need to provide it to the 
constructor.  You can provide each property with a default value if desired.


## Type Hinting

It's easy to create specific classes that embody our schemas -- that lets us really glue our application together by 
leveraging type-hinting.

Just declare a child class that extends the `Dto` class and define a protected `$schema` variable.  Now you don't 
need to pass a schema as the 2nd argument to the constructor because it's already defined in the object.

```php
<?php
use Dto\Dto;

class Person extends Dto
{
    protected $schema = [
        'type' => 'object',
        'properties' => [
            'first_name' => ['type' => 'string'],
            'last_name' => ['type' => 'string'],
            'birth_year' => ['type' => 'integer'],
        ],
        'additionalProperties' => false,
        'required' => ['first_name', 'last_name', 'birth_year']
    ];
    
}
```

Now our application can use the `Person` object and freely type-hint it for method arguments or class dependencies.

```php
$person = new Person([
     'first_name' => 'Nelson',
     'last_name' => 'Mandela',
     'birth_year' => 1918,
]);

function sayHello(Person $person) 
{
    // ... greet
}
```

See [Objects](Object) for more information on working with objects.  [Getting](Getting) and [Setting](Setting) to learn about the particulars 
of interacting with objects.


## Next: Arrays

[Getting Started: Arrays](GettingStartedArrays)
