# Result Set

One of the most common scenarios during application development is returning a list of results, e.g. the results from a database query.
We end up with an array (i.e. a collection) where each record has the same fields.  When describing this scenario with DTOs,
we will use one DTO to describe a single result and another DTO to describe the collection. 


## Single Object

Let's start with the DTO that describes a single record, in this example a product:

```
namespace MyApp\Dto;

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

## Collection of Objects

Next, we want to define a collection of these objects.  It ends up being an array where each member must be an instance of a specific DTO.

```
namespace MyApp\Dto;

class ProductCollectionDto extends \Dto\Dto
{
    protected $template = [];

    protected $meta = [
            '.' => [
                'type' => 'array',
                'values' => [
                    'type' => 'dto',
                    'class' => 'MyApp\Dto\ProductDto'
                ]
            ]
        ];
}
```

Remember that the "." location describes the ArrayObject itself: it is particularly useful when defining a collection like this.
Namespaces are included in the example so you can see how the fully qualified classnames are used when referencing another DTO.

## Putting them Together



```
$productCollection = new ProductCollectionDto();

$productCollection[] = new ProductDto([
    'sku' => 'abc123',
    'name' => 'Sproket',
    'price' => 9.99
]);

$productCollection[] = new ProductDto([
    'sku' => 'zyx456',
    'name' => 'Grommet',
    'price' => 3.35
]);

print_r($productCollection->toArray()); 

/*
Outputs:
Array
(
    [0] => Array
        (
            [sku] => abc123
            [name] => Sproket
            [price] => 9.99
        )

    [1] => Array
        (
            [sku] => zyx456
            [name] => Grommet
            [price] => 3.35
        )

)
*/

// Or perhaps you would loop over the collection:
foreach ($productCollection as $product) {
    print_r($product->toArray());
}

/*
Outputs:
Array
(
    [sku] => abc123
    [name] => Sproket
    [price] => 9.99
)
Array
(
    [sku] => zyx456
    [name] => Grommet
    [price] => 3.35
)
*/
```

## Leveraging the Constructor

You can pass a complex result set into the collection's DTO constructor.  This might be the case, for example, if you have issued a database query and get an array of associative arrays back as your results:

```
$results = query_the_database();

$productCollection = new ProductCollectionDto($results);
```

Remember: this only works if `$results` are expressed as an array.