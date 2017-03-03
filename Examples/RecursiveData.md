# Recursive Data

DTOs and their schemas are recursive patterns, like [fractals](https://en.wikipedia.org/wiki/Fractal).  Each node of 
DTO is another DTO, described by its own schema.  This property allows our data definitions to be very flexible.

Consider data that would describe a person.  Each person has a mother and a father, who in turn, have mothers and 
fathers.  We can represent this common data structure using a schema like the following:

```php
<?php
class Person extends \Dto\Dto
{
    protected $schema = [
        'id' => 'person',
        '$ref' => '#/definitions/person',
        'definitions' => [
            'person' => [
                'type' => 'object',
                'properties' => [
                    'name' => ['type' => 'string'],
                    'mother' => [
                        '$ref' => '#/definitions/person'
                    ],
                    'father' => [
                        '$ref' => '#/definitions/person'
                    ],
                ]
            ]
        ]
    ];
}
```

The trick here is our use of the `$ref` keyword.  This can point to a fully qualified DTO classname, to a json file 
(local or remote), and it can also point to internal "in-line" definitions.  The last option is what we're after.  
When your `$ref` begins with `#`, it indicates that it's pointing to the current schema.  It must point to a node 
within the `definitions` object, as in our case `#/definitions/person`.  You can see that our root-level schema _and_
the "mother" and "father" properties all point to `#/definitions/person`: they are all "Person" DTOs.
 
Let's try it out.  

```php
// With DTOs:
$person = new Person(['name' => 'Bob']);
$person->mother = new Person(['name' => 'Lily']);
$person->father = new Person(['name' => 'Scott']);

print_r($person->toArray());

/* 
Outputs:
Array
(
    [name] => Bob
    [mother] => Array
        (
            [name] => Lily
        )

    [father] => Array
        (
            [name] => Scott
        )

)
*/
```

We could accomplish the same thing like this:

```php
$person = new Person();
$person->name = 'Bob';
$person->mother = ['name' => 'Lily'];
$person->father = ['name' => 'Scott'];
```

Or we could do it this way:

```php
$person = new Person(['name' => 'Bob', 'mother'=> ['name' => 'Lily'], 'father' => ['name' => 'Scott']]);
```

But we cannot do this:

```php
$person = new Person();
$person->name = 'Bob';
// Uh-oh: InvalidObjectValueException: The property "mother" does not exist on this object.
$person->mother->name = 'Lily';
```

The problem with the last one is that we are trying to write data (a name) to the "mother" property before that 
object exists.  That is why the previous examples worked and the last one didn't.  In some cases, this situation can 
be avoided by providing a viable default value, however when we are dealing with _recursive_ data structures, *we 
can't do that*.  Why?  Our memory will be exhausted: the person's default mother will spawn a default mother, who 
will spawn a default mother, and so on forever until PHP crashes.