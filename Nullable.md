# Nullable

If you have ever worked with database table schemas, you know that you can declare a column as `DEFAULT NULL` to make it nullable.  Likewise, Your DTO properties may contain `null` values when the corresponding [Meta Data](Meta_Data) has had "nullable" set to true.

The default behavior is that properties are not allowed to be null.  If a property should allow null as a valid value, you must set the "nullable" attribute in that property's meta data to true.
 
Consider this example -- everybody has a name.  Not everybody has a dog, so we declare "dog_name" as nullable.

```
<?php
class Person extends \Dto\Dto
{
    protected $template = [
        'name' => '',
        'dog_name' => null          // a default value of null should always be accompanied by meta data 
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
        'name' => '',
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


## Default Values of Null

**BEWARE of null values in your data template!**  When you define a default value as a null in your data template and you do not have meta data to clarify, there is no way to tell whether you want that property to hold a single value (e.g. a string) or multiple values (e.g. an array).  That wrecks any notion of a consistent object structure in your DTO!  

Have a look at the following example:

```
class Mystery extends \Dto\Dto {
    protected $template = [
        'thing' => null
    ];
}

$mystery = new Mystery();
$mystery->thing = 'A String'; // treat it as a scalar value

print_r($mystery->toArray());
/*
Outputs:
Array
(
    [thing] => A String
)
*/

$mystery->thing = ['magical', 'stuff']; // treat it as an array
print_r($mystery->toArray());

/*
Outputs:
Array
(
    [thing] => Array
        (
            [0] => magical
            [1] => stuff
        )

)
*/
```

Uh oh! Chances are that this is not what you want when trying to have consistent object structure throughout your application.

The cause of this problem is because nulls are neither a scalar value nor an array (in PHP at least).  The DTO class cannot perform even basic sanity checks to filter values based on whether or not they are scalar or arrays, so it defaults to a weird "unknown" data type, which essentially lets _anything_ through.  

If your data template uses a default value of an empty string or an empty array, then at least the DTO can do some preliminary gate-keeping and enforce that values written to that location match the general data type.   singular (such as a string or an integer) or a "composite" value (such as an array).  

**If you use a null value in your data template, always define a data type in your meta data!**


Read more about the available [Data Types](Data_Types) to ensure that you never run into the "null problem" with your DTOs.
