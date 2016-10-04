# Child DTOs

One of the most important and powerful features of DTO schema definitions is the ability of one schema to reference another.  This is done by using the "dto" type in your meta definition, e.g.

```
protected $meta => [
    'type' => 'dto',
    'class' => 'Fully\Qualified\ClassName'
]
```

Here's an example of a ContactDto referencing an AddressDto.  A namespace is used to demonstrate the proper way to list a fully qualified classname:

```
<?php
namespace My\App;

require_once 'vendor/autoload.php';

class ContactDto extends \Dto\Dto
{
    protected $template = [
        'name' => '',
        'address' => null,
    ];

    protected $meta = [
        'name' => ['type' => 'string'],
        'address' => [
            'type' => 'dto',
            'class' => 'My\App\AddressDto'
        ],
    ];
}

class AddressDto extends \Dto\Dto
{
    protected $template = [
        'city' => '',
        'state' => '',
    ];

    protected $meta = [
        'city' => ['type' => 'string'],
        'state' => ['type' => 'string'],
    ];
}


$contact = new ContactDto();
$contact->name = 'Big Bird';
$contact->address->city = 'New York City';
$contact->address->state = 'NY';

print_r($contact->toArray());

/*
Outputs: 
Array
(
    [name] => Big Bird
    [address] => Array
        (
            [city] => New York City
            [state] => NY
        )

)
*/
```

Each DTO can be defined independently with its own data template and meta definitions. 

See the example on [Nested Data](Nested_Data) for more information on navigating deep hashes.