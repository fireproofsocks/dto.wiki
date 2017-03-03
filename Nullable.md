# Nullable

If you have ever worked with database table schemas, you know that you can declare a column as `DEFAULT NULL` to make it nullable.

With DTOs, the trick is that the `type` parameter can hold an _array_ of types.  This can get really weird really 
quickly if you define nonsensical types, but the most common usage here is to define an array that includes your 
normal type and null.

```php
<?php
class MyNullableString extends \Dto\Dto
{
    protected $schema = [
        'type' => ['string', 'null']
    ];
    
}
```

Then you can use the DTO:

```php
<?php
$x = new MyNullableString(); // assumes null

$x->hydrate('My string!');
$x->hydrate(null); // back to null
```

In an object schema where you want a property to be nullable, just apply the array of types to the property's "type":

```php
<?php
class MyObject extends \Dto\Dto
{
    protected $schema = [
        'type' => 'object',
        'properties' => [
            'my_nullable_string' => ['type' => ['string', 'null']],
            'my_string' => ['type' => 'string']
         ]
    ];
}

// This is ok
$o = new MyObject(['my_nullable_string' => null, 'my_string' => '']);
```


## Warning

For convenience, when a single type is declared for any schema, type-casting is performed.  However, when you have an
 array of types, type-casting cannot be inferred: it won't be clear which type should be used.