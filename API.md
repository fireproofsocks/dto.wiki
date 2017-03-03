# API

Straight from the `DtoInterface`, here are the methods available to your DTO objects.

------------ 

## hydrate

### Description 

`void hydrate(mixed $value)`

Hydrate fills the object with the given value.  The DTO constructor calls this method.  For DTOs containing scalar 
values, the hydrate method is the only way to update the value.

### Parameters

- `$value` - mixed value.

### Return Values

No value returned.

------------

## get

### Description 

`mixed get(string $key)`

Get the value at the given key or index (depending on whether the DTO is an object or array).

### Parameters

- `$key` - a string for object keys, an integer for array indexes. 

### Return Values

Mixed.

------------

## set

### Description
 
`set(mixed $index, mixed $value)`

### Parameters

- `$index` - a string for object keys, an integer for array indexes.
- `$value` - mixed value

### Return Values

No value returned.

------------

## forget

### Description 

`forget(mixed $index)`

Unset the array index or the object key.

### Parameters

- `$index` - a string for object keys, an integer for array indexes.

### Return Values

No value returned.

------------

## exists

### Description 

`boolean exists($index)`

### Parameters

- `$index` - a string for object keys, an integer for array indexes.

### Return Values

This method returns a boolean value indicating whether or not the index/key exists.

------------

## getSchema

### Description 

`array getSchema()`

### Parameters

No parameters.

### Return Values

This method returns a PHP array.

------------

## toObject

### Description 

`object toObject()`

### Parameters

This method accepts no parameters.

### Return Values

This method returns a stdClass object representation of the stored data.
 
### Exceptions



------------

## toArray

### Description 

`array toArray()`

### Parameters

This method accepts no parameters.

### Return Values

This method returns a PHP array.

------------

## toJson

### Description 

`string toJson([$pretty boolean])`

### Parameters

`$pretty` boolean. If true, the JSON returned will be formatted using the `JSON_PRETTY_PRINT` option.

### Return Values

This method returns a JSON string representing the DTO values. 

------------

## toScalar

### Description 

`mixed toScalar()`

### Parameters

This method accepts no parameters.

### Return Values

This method returns a scalar value (either a string, boolean, integer, number, or null).

### Exceptions

------------

## getStorageType

### Description 

`string getStorageType()`

### Parameters

This method accepts no parameters.

### Return Values

This method returns a string (object|array|scalar) indicating how the DTO is storing data.