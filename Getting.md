# Getting Your Data

The data type affects how you access your data.  The DTO class forces you to think carefully about the type of your 
data.  Array notation is reserved for type = array, e.g `$dto[3]`.  Object notation is reserved for type = object, 
e.g. `$dto->foo`.  


## Arrays

```
// Getting data from an array DTO
print $dto[3]; 
```

## Objects

```
// Getting data from an object DTO
print $dto->x; 
```

## Scalars

```
// Getting data from a scalar DTO
print $dto;
// or
print $dto->toScalar();
```

----------------
# Methods

## toArray()

Returns the contents of your DTO as a PHP associative array.

```
print_r($dto->toArray());

// May return an associative array:
Array
(
    [x] => xray
    [y] => yellow
)

// Or an PHP's version of an array 
Array
(
    [0] => a
    [1] => b
    [2] => c
)
```

You cannot use this function if your DTO is storing a scalar value.


## toObject()

```
print_r($dto->toObject());

// As an object:
stdClass Object
(
    [x] => xray
    [y] => yellow
)

// Or if your DTO is an array 
stdClass Object
(
    [0] => a
    [1] => b
    [2] => c
)
```
You cannot use this function if your DTO is storing a scalar value.

## toScalar()

If your DTO stores a scalar, you cannot represent it as a PHP array or a PHP stdClass Object, so the `toScalar` can 
be useful.

```
var_dump($dto->toScalar());
// returns a string:
string(9) "Something"
// or an integer:
int(123)
// or a boolean:
bool(true)
```

This method is available on properties on an object DTO (remember: each property of a DTO is also a DTO).

```
var_dump($dto->foo->toScalar());
// returns a string:
string(11) "Some String"
```

The DTO class does implement the `__toString()` method, so in many cases you can simply access your object or 
property.  As with other classes that store strings, sometimes you need to force the object to give up its secrets.  
Using the `toScalar()` method will return the contents of the DTO in the appropriate type, be it string, boolean, 
integer, number, or null.

## toJson()

JSON supports composite data (i.e. objects and arrays) as well as scalar data (strings, booleans, integers, numbers, 
and nulls), so unlike the other methods, it has no restrictions on the type of data stored.

```
print $dto->toJson();

// May return something like this for an object:
{"x":"xray","y":"yellow"}

// May return something like this for an array:
["a","b","c"]

// May return something like this for a string:
"Some String"

// May return something like this for an integer:
123

// May return something like this for a boolean:
true

// Returns null for a null value:
null
```