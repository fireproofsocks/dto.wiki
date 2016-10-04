[![Build Status](https://travis-ci.org/fireproofsocks/dto.svg?branch=master)](https://travis-ci.org/fireproofsocks/dto) [![codecov](https://codecov.io/gh/fireproofsocks/dto/branch/master/graph/badge.svg)](https://codecov.io/gh/fireproofsocks/dto)

Welcome to the DTO wiki!

Before you start, get the package installed by following the [Installation] instructions.

# Getting Started

> Read through a few of the examples to get a handle on what a DTO is and does.  You'll be using them in no time!

The most common scenario for using a DTO is when you define an object template with sensible defaults.

```
<?php
class BookDto extends \Dto\Dto
{
    protected $template = [
        'title' => 'Default Title Here',        // string
        'pages' => 0,                           // integer
        'hardcover' => true                     // boolean
    ];
}
```

> _We will use this Book example throughout this page._

When you instantiate an instance of your object, you will have all properties available and basic data-types enforced:

```
require_once 'vendor/autoload.php'; 

$book = new BookDto();
print_r($book->toArray()); 
/*
Outputs:
Array
(
    [title] => Default Title Here
    [pages] => 0
    [hardcover] => 1
)
*/
```

-------------------------------

## Updating Properties

By defining a sample array, you have a reusable object structure.  You can modify the properties on your object, just as you might expect.  You can use array notation or object notation, or you can even use the `set()` method.  Check out each variation:


```
$book = new BookDto();

$book->title = 'Little Red Riding Hood';
$book['pages'] = 42;
$book->set('hardcover', false);

print_r($book->toArray()); 
/*
Outputs:
Array
(
    [title] => Little Red Riding Hood
    [pages] => 42
    [hardcover] =>
)
*/
```

## Setting Properties in Bulk

You don't need to set properties one at a time.  You can pass an array to the object constructor to set properties:

```
$my_book = [
    'title' => 'Don Quixote',
    'pages' => '456',
    'hardcover' => true,
];

$book = new BookDto($my_book);

/*
Outputs:
Array
(
    [title] => Don Quixote
    [pages] => 456
    [hardcover] => 1
)
*/
```

## Reading Properties

Just like how you can update properties using a few different methods, likewise you can _read_ those properties in a few different ways.  Continuing with our `$book` object, we will again explore the different methods available:

```
echo $book['title'];        // prints 'Little Red Riding Hood'
echo $book->get('pages');   // prints 42
var_dump($book->hardcover); // prints bool(false)
```

## Dumping Properties

The `toArray()` method you have already seen in action.  You can also express your DTO as an object or as JSON using the `toObject()` or `toJson()` methods, respectively.

### As Object

```
$book = new BookDto();

print_r($book->toObject);

/*
Outputs:
stdClass Object
(
    [title] => Default Title Here
    [pages] => 0
    [hardcover] => 1
)
*/
```

### As JSON

```
$book = new BookDto();

print_r($book->toJson());

/*
Outputs:
{"title":"Default Title Here","pages":0,"hardcover":true}
*/
```

For simpler debugging, you can trigger the `JSON_PRETTY_PRINT` option by passing `true` to the `toJson()` method:

```
$book = new BookDto();

print_r($book->toJson(true));

/*
Outputs:
{
    "title": "Default Title Here",
    "pages": 0,
    "hardcover": true
}
*/
```


### Type Casting

You can use [type-casting](http://php.net/manual/en/language.types.type-juggling.php) to achieve the same result as `toArray()` in most cases:

```
print_r((array) $book);
/*
Outputs:
Array
(
    [title] => Default Title Here
    [pages] => 0
    [hardcover] => 1
)
*/
```

This can get a bit trickier if you have deeply nested objects, but it's all behavior derived from PHP's ArrayObject container.

--------------------------------------

## Structure is Enforced

What happens if you try to add some other property to your DTO that was not defined?  The DTO simply ignores all other attributes that were not defined in its template.

```
$book = new BookDto();

$book->color = 'blue';

print_r($book->toArray()); 

/*
The "color" attribute is ignored:
Array
(
    [title] => Default Title Here
    [pages] => 0
    [hardcover] => 1
)
*/

```

The same behavior applies when passing bulk attributes to the constructor: only properties defined in the template are picked up:

```
$my_book = [
    'title' => 'Don Quixote',
    'pages' => '456',
    'hardcover' => true,
    'color' => 'purple'         // <-- this gets ignored
];

/*
Output:
Array
(
    [title] => Don Quixote
    [pages] => 456
    [hardcover] => 1
)
*/
```

## Forcing New Properties

The ability to ignore unwanted properties and "listen for" the ones you want can be extremely useful when consuming API responses are large database records that you only want a small portion of -- it is the DTO's _raison d'etre_.  However, sometimes you need to bend the rules, and you can do that by using the `set()` method:

```
$book = new BookDto();
$book->set('color, 'blue', true); // the 3rd argument forces the DTO to bypass all filters. 

/*
Outputs:
Array
(
    [title] => Default Title Here
    [pages] => 0
    [hardcover] => 1
    [color] => blue
)
*/
```

## Getting Strict

Sometimes, we don't want to simply ignore invalid properties being set on our object.  Sometimes, we want to throw an exception and halt the execution.  This can be done by making your classes extend the `\Dto\DtoStrict` class:

```
<?php
class BookDto extends \Dto\DtoStrict
{
   // ... everything else the same...
```

Now if you attempt to set a property that has not been defined in your object template, an exception is thrown:

```
$book = new BookDto();

$book->color = 'blue';

// Throws this:
// PHP Fatal error:  Uncaught exception 'Dto\Exceptions\InvalidLocationException'
```

Likewise, trying to jam the constructor full of undefined properties will throw an exception when extending the `DtoStrict` class:

```
$my_book = [
    'title' => 'Don Quixote',
    'pages' => '456',
    'hardcover' => true,
    'color' => 'purple'
];

$book = new BookDto($my_book);

// Throws this:
// PHP Fatal error:  Uncaught exception 'Dto\Exceptions\InvalidLocationException'
```

It's up to you whether or not your application needs this kind of behavior, but it's there if you want it.  You may even consider overriding the `handleException` method to implement your own logging or handling to achieve the exact behavior you want when building your DTOs.  See the page for [Custom Exception Handling](Custom_Exception_Handling) for more information.

--------------------

## Data Types

Now that we've discussed object structure, let's look at data types a bit more closely.  You may not have realized it, but the default values that are set in our DTO $template affect the data types that are allowed for those properties.  Let's continue with our Book DTO class, which was defined like this:

```
<?php
class BookDto extends \Dto\Dto
{
    protected $template = [
        'title' => 'Default Title Here',
        'pages' => 0,
        'hardcover' => true
    ];
}
```

The DTO class will attempt to detect the appropriate data type for each property from the default value provided.

> **A variable's data type is important,** specially when converting to JSON. Notice that string fields are quoted whereas integer and boolean fields are not.

```
$book = new BookDto();

$book->pages = 'Forty Two';

echo $book->pages; // 0
```

Why is "pages" 0?  Because it was considered to be an integer field, so all values set there were filtered as integers.  In other words, the string 'Forty Two' was passed through the `intval()` function, and strings _usually_ have a integer value of zero, except when the string _starts_ with digits.

```
echo intval('Rock Me Amadeus'); // 0
echo intval('99 Luftballons');  // 99  <-- Gotcha!
```

We are allowed to set values to any property that exists in our DTO data template, but the values will be filtered according to its data type.  Take a look at the boolean "hardcover" field.

```
$book = new BookDto();

$book->hardcover = 'Strings are True';

var_dump($book->hardcover); // bool(true)
```

Why is "hardcover" boolean true?  For the same reason that "Forty Two" ended up as zero in the "pages" field: it was filtered according to the data type detected in the template.  In this case, the default value was a boolean, so the DTO assumes that all values for that property will be boolean values.  Read about [Mutators](Mutators) and [Supported Data Types](Data_Types) for more information.

Strings are the most forgiving field, so you can set the book's title to whatever you want, within limits: you must set scalar values to scalar locations and arrays to array locations.  This preserves the structure of the DTO object.  If you try to set your book title to be an array, you will get an exception thrown. 

```
$book->title = ['ministry', 'of', 'silly', 'walks'];

// Throws:
// PHP Fatal error:  Uncaught exception 'Dto\Exceptions\InvalidDataTypeException' with message 'Cannot write non-scalar value to scalar location ".title"'
```

You can explicitly define the data type to be used for each property in the `$meta` array, including whether or not a field should allow null values.  See the page on [Meta Data](Meta_Data) for more information on getting specific with your data definitions.  

## Forcing Values

We can bypass our restrictions on data types by using the `set()` method, just like we saw previously in the section on "Forcing New Properties".

```
$book = new BookDto();
$book->set('pages, 'Forty Two', true); // the 3rd argument forces the DTO to bypass all filters.

print_r($book->toArray());

/*
Outputs:
Array
(
    [title] => Default Title Here
    [pages] => Forty Two
    [hardcover] => 1
)
*/
```

Be judicious in your use of this feature -- if you're using it a lot then perhaps you need to rethink your DTO definitions.

-------------------

# Next

Is this making sense?  Learn about [Meta Data](Meta_Data) to see how you can further refine your objects and their properties.

Still not sure about DTOs?  Check out the [FAQ Page](FAQ) to clear up any questions you may have.