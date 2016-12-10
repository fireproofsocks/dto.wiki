# Custom Data Types

In addition to making use of the native [Data Types](Data_Types) offered by the `Dto` class, you can define your own custom data types.  Think of these as custom field types to extend the standard fare of string, integer, boolean, or float field types.

A custom data type is a good way to enforce a consistent format or validation rules to be used by multiple fields across multiple DTOs.  Each location (or "field") in your DTO contains only *one* value.  If that value is an array or a hash, then you should consider defining another DTO to describe that part of your DTO and reference it as a [Child DTO].  Custom Data Types are best suited for single values (i.e. scalars).

Defining a custom data type means that you must define a [Custom Mutator Method](Custom_Mutators).  A good place for these methods could be in a shared base class or in a [trait](http://php.net/manual/en/language.oop5.traits.php).  The only requirement is that your DTO object can access a member function of its class that corresponds to the type name. 

## Example: Currency

One of the most common scenarios is wanting to store currency.  Internally, PHP (or Javascript) would store the number as a float, but this can be unsightly because any trailing zeros will be trimmed out.

```
class ProductDto extends \Dto\Dto
{
    protected $template = [
        'sku' => '',
        'name' => '',
        'price' => 0.0
    ];

    protected $meta = [
        'sku' => [
            'type' => 'string'
        ],
        'name' => [
            'type' => 'string'
        ],
        'price' => [
            'type' => 'float'
        ]
    ];
}
```

Now if we use the `ProductDto`, let's look carefully at what happens to our prices:

```
$productDto = new ProductDto([
    'sku' => 'abc123',
    'name' => 'Sproket',
    'price' => 9.50
]);

print_r($productDto->toArray());
/*
Outputs:
Array
(
    [sku] => abc123
    [name] => Sproket
    [price] => 9.5
)
*/
```

We get a price of `9.5` instead of `9.50`, which may not be what we want.  To force the numbers to always be stored with 2 decimal places, we can use PHP's `number_format` function and a [Custom Mutator Method](Custom_Mutators) for a new "currency" field type.  
All we do is change the "type" parameter of our "price" field to "currency", then supply a custom field type mutator function:

```
class ProductDto extends \Dto\Dto
{
    protected $template = [
        'sku' => '',
        'name' => '',
        'price' => 0.0
    ];

    protected $meta = [
        'sku' => [
            'type' => 'string'
        ],
        'name' => [
            'type' => 'string'
        ],
        'price' => [
            'type' => 'currency'
        ]
    ];

    protected function mutateTypeCurrency($value, $index, array $meta = []) {
        return number_format($value, 2, '.', '');
    }
}
```

Now, the same code snippet outputs the result we want:

```
$productDto = new ProductDto([
    'sku' => 'abc123',
    'name' => 'Sproket',
    'price' => 9.50
]);

print_r($productDto->toArray());
/*
Outputs:
Array
(
    [sku] => abc123
    [name] => Sproket
    [price] => 9.50
)
*/
```

Be careful though: using the PHP float primitive is more efficient and when you convert it to JSON, the result will not be quoted.

Using type of "float": `"price":9.5`
Using type of "currency": `"price":"9.50"`

It's a subtle difference, but it may matter in some parsing situations.