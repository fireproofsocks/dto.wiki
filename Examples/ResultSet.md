# Result Set

One of the most common scenarios during application development is returning a list of results, e.g. the results from a database query.
We end up with an array (i.e. a collection) where each record has the same fields.  When describing this scenario with DTOs,
we will use one DTO to describe a single result and another DTO to describe the collection. 


## Single Object

Let's start with the DTO that describes a single record, in this example a product:

```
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

## Collection of Objects

Next, we want to define a collection of these objects.  It ends up being an array where each member must be an instance of a specific DTO.

```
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