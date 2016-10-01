# Nullable

Values may also be `null`.  If you have ever worked with database table schemas, you know that you can declare a column as `DEFAULT NULL` to make it nullable.  The mutators allow for values to be `null` when the field has been declared as nullable in its [Meta Data](Meta_Data).

The default behavior is that properties are not allowed to be null.  If a property should allow null as a valid value, you must set the "nullable" attribute in that property's meta data to true.
 
Consider this example -- everybody has a name.  Not everybody has a dog, so we declare "dog_name" as nullable.

```
<?php
class Person extends \Dto\Dto
{
    protected $template = [
        'name' => null,
        'dog_name' => null
    ];
    
    protected $meta = [
        'name' => [
            'type' => 'scalar',
            'nullable' => false     // by default, nullable will be false, so you could omit this
         ],
        'dog_name' => [
            'type' => 'scalar',
            'nullable' => true
         ]
    ];
}
```

We can try to set a non-nullable property to null, but the best we will get is an empty string because the [string mutator](Mutators) relies on [strval()](http://php.net/manual/en/function.strval.php):
 
```
$person = new Person();
$person->name = null;       // will be cast to a string!
$person->dog_name = null;
var_dump($person->toArray());

/*
Outputs:
array(2) {
  ["name"]=>
  string(0) ""
  ["dog_name"]=>
  NULL
}
*/
```

## Nullable Arrays etc.

A property that holds an array, hash, or child DTO can also be nullable.  Just declare its meta data with "nullable" set to true:

```
class Person extends \Dto\Dto
{
     protected $template = [
        'name' => null,
        'children' => []
     ];

    protected $meta = [
        'name' => [
            'type' => 'scalar',
        ],
        'children' => [
            'type' => 'array',
            'nullable' => true
        ]
    ];
}

$person1 = new Person();
$person1->name = 'Kanye';
$person1->children[] = 'North';
$person1->children[] = 'Saint';
var_dump($person1->toArray());

/*
Outputs:
array(2) {
  ["name"]=>
  string(5) "Kanye"
  ["children"]=>
  array(2) {
    [0]=>
    string(5) "North"
    [1]=>
    string(5) "Saint"
  }
}
*/


$person2 = new Person();
$person2->name = 'Eunuch';
$person2->children = null;
var_dump($person2->toArray());

/*
Outputs:
array(2) {
  ["name"]=>
  string(6) "Eunuch"
  ["children"]=>
  NULL
}
*/
```

Pay attention to the default values - null values will be [mutated](Mutators) if the field is not nullable. 


## Unknown Data Types

One [gotcha](https://en.wikipedia.org/wiki/Gotcha_(programming)) that you may encounter comes up when you haven't bothered to thoroughly define your meta data.  What would the previous example look like if we hadn't bothered to declare the type of the "name" property?

```
<?php
class Person extends \Dto\Dto
{
    protected $template = [
        'name' => null,
        'dog_name' => null
    ];
    
    protected $meta = [
        'dog_name' => [
            'type' => 'scalar',
            'nullable' => true
         ]
    ];
}
```

The output may not be what you expect: the "name" property is now allowed to be null:

```
$person = new Person();
var_dump($person->toArray());

/*
Outputs:
array(2) {
  ["name"]=>
  NULL
  ["dog_name"]=>
  NULL
}
*/
```

If this distinction is important for your application, be sure to always explicitly define your meta data.  See the [Meta Data](Meta_Data) page for details.

What ends up happening is that you are allowed to set your property of type=unknown to any scalar value _or null_.  If your template data had a non-scalar default value, then the only filtering that occurs is ensuring that you keep the loose data types consistent: you set a scalar property with an array value and vice-versa. 


