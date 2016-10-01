# Mutators

The DTO class relies on [Mutator Methods](https://en.wikipedia.org/wiki/Mutator_method) to support the types of data that it may encounter.  Mutators are similar to setters, but because the PHP internals handle data storage inside the parent ArrayObject class, I felt that the word "mutators" better described what these functions actually do: they filter a value and return it.
 
Here is a list of the internal methods in the DTO class, corresponding to the available [Data Types](Data_Types):

| **Method** | **Returns Data Type** | **Description**|
|--------|-----------|------------|
| `mutateTypeBoolean` | _boolean_ | applies [boolval()](http://php.net/manual/en/function.boolval.php) to a value, forcing it to be represented as either `true` or `false`. |
| `mutateTypeScalar` | _string_ | applies [strval()](http://php.net/manual/en/function.strval.php) to a value |
| `mutateTypeInteger` | _integer_ | applies [intval()](http://php.net/manual/en/function.intval.php) to a value, forcing it to be represented as a whole number (e.g. -1, 0, 1, 2, ...) |
| `mutateTypeFloat` | _float_ | applies [floatval()](http://php.net/manual/en/function.floatval.php) to a value, forcing it to be represented as a number (including decimal points) |
| `mutateTypeArray` | _array_ | casts the value to an array and strips out any keys (this makes for clean JSON conversion), and then treats the value as a hash. |
| `mutateTypeHash` | _array_ | returns an instance of the current DTO, but with a subset of its template and meta data. |
| `mutateTypeDto` | _object_ | similar to a hash, but instead of spawning a child of the current DTO, this instantiates an instance of a different DTO and returns it. |

Notice the naming pattern of the functions: 

> "mutateType" + _type_ 

The naming convention is important if you ever need to write your own [Custom Mutators](Custom_Mutators).