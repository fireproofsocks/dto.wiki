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