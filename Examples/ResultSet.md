# Result Set

One of the most common scenarios during application development is returning a list of results, e.g. the results from a database query.
We end up with an array (i.e. a collection) where each record has the same fields.  When describing this scenario with DTOs,
we will use one DTO to describe a single result and another DTO to describe the collection. 


## Single Object

Let's start with the DTO that describes a single record, in this example a product:

```php
<?php
class ProductDto extends \Dto\Dto
{
    protected $schema = [
        'type' => 'object',
        'properties' => [
            'sku' => [
                'type' => 'string'
            ],
            'name' => [
                'type' => 'string'
            ],
            'price' => [
                'type' => 'number'
            ]
        ]
    ];
}
```

You can use the DTO whenever you need to refer to a single product.  


### More Explicit

It can be useful to implement specific restrictions on the parameters, e.g. restrictions that might arise from 
limitations in the database, or restrictions imposed by business rules.  Consider the following version of the 
`ProductDto`:

```php
<?php
class ProductDto extends \Dto\Dto
{
    protected $schema = [
        'type' => 'object',
        'properties' => [
            // The SKUs in this business always begin with a 3-letter department code followed by a dash, then digits
            'sku' => [
                'type' => 'string',
                'minLength' => 6,
                'maxLength' => 16,
                'pattern' => '^[A-Z]{3}-[0-9]*$'
            ],
            // The name is stored in a MySQL VARCHAR(255) column
            'name' => [
                'type' => 'string',
                'minLength' => 1,
                'maxLength' => 255
            ],
            // Price must be greater than (and not equal to) zero
            'price' => [
                'type' => 'number',
                'minimum' => 0,
                'exclusiveMinimum' => true
            ]
        ]
    ];
}
```

This more detailed version of the DTO can help enforce your data integrity.




## Collection of Objects

Next, we want to define a collection of these objects where each member of the array must be in a specific format.  
You can define an array with a specific schema for its items, e.g. 

```php
<?php
class ProductCollectionDto extends \Dto\Dto
{
    protected $schema = [
        'type' => 'array',
        'items' => [
           'type' => 'object',
           'properties' => [
               'sku' => [
                   'type' => 'string'
               ],
               'name' => [
                   'type' => 'string'
               ],
               'price' => [
                   'type' => 'number'
               ]
           ]
       ]
    ];
}
```

It can, however, be more useful to reference the individual DTO and reuse its definition.  We do this using the 
`$ref` keyword:

```php
<?php
class ProductCollectionDto extends \Dto\Dto
{
    protected $schema = [
        'type' => 'array',
        'items' => [
           '$ref' => 'ProductDto'
       ]
    ];
}
```

The `$ref` keyword is very powerful.  It accepts as an argument a fully qualified PHP classname of another DTO 
instance OR a full path to a `.json` file, including ones accessible via http.  Using a PHP classname is often the 
most logical when we are developing with PHP.  Even if we have `.json` files, it can be tricky to define a full path 
to them.