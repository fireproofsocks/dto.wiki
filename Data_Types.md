# Data Types

The following data types are supported by the DTO $meta definitions.  The DTO class tries to help smooth over the PHP "wart" that is arrays: in PHP array are hashes with numeric keys, but when you convert them to JSON, you want them to be real arrays _without_ keys.

## Scalar Types (Single Values)

**Type** | **Description** | **JSON Example** 
--------- | ------------- | -------------
`boolean` | A true or false value | `true`
`scalar` | Any string value | `"Bathtub"`
`string` | An alias for `scalar` | `"Bathtub"`
`integer` | Any whole number without decimals | `42`
`float` | any number, including decimals | `42.5`
 
## Composite Types (Multi-value)

**Type** | **Description** | **JSON Example** 
--------- | ------------- | -------------
`array` | A list of values | `["ant", "boy", "cat"]`
`hash` | A set of key/value pairs | `{"fruit":"lemon"}`
`dto` | References another DTO | `{"fruit":"lemon"}`

## Unknown Type 

There is one more data type that gets used internally when a data template uses a null default value, but has no meta data: type "unknown".  In the case of a null value in your data template, it's impossible for PHP to tell if you meant for that property to hold a single value or a composite value (like an array), so the auto-detection process falls back to an "unknown" data type, which is essentially a free-for-all pass-thru: any data is allowed.
 

-------------------

## Boolean


## Scalar

## Integer

## Float

## Array

## Hash


------------

## What about Currency?

If you want to store values that always have 2 decimal places (e.g. for American Dollars), then you have a couple options.

First: format the value in your views where it needs to be displayed as having 2 decimal places.  This would allow the DTO and any JSON intermediary to store the data as a numeric float.  In JSON, a float's value will _not_ be quoted, and unnecessary zeros will be omitted.  For example, "42.50" would be expressed as 42.5 (unquoted).  This makes for more efficient storage and validation in your JSON data, but it means more work for your views.

Second: define your own custom data type.  You can store the value as a string (i.e. always quoted in JSON).  Defining a custom type mutator can do this for you.

See [Defining Custom Data Types](Custom_Data_Types) for how to extend this list.