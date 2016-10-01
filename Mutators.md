# Mutators

The DTO class already relies on value mutation to support the types of data that it may encounter.

| Method | Data Type | Description|
|--------|-----------|------------|
| `mutateTypeBoolean` | _boolean_ | any true or false value |
| `mutateTypeScalar` | _string_ | any string value |
| `mutateTypeInteger` | _integer_ | any whole number (-1, 0, 1, 2, ...) |
| `mutateTypeFloat` | _float_ | any number (including decimal points) |
| `mutateTypeArray` | _array_ | a composite data type, consisting of a list of values |
| `mutateTypeHash` | _array_ | a composite data type, consisting of key value pairs |
| `mutateTypeDto` | _object_ | a composite data type which references another DTO class |



## Nullable

Values may also be `null`.  If you have ever worked with database table schemas, you know that you can declare a column as `DEFAULT NULL` to make it nullable.  The mutators allow for values to be `null` when the field has been declared as nullable in its [Meta Data](MetaData).


See [Custom Mutators](CustomMutators) for examples on how to build your own mutators.