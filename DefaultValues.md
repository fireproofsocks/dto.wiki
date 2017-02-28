# Default Values

It is often a good idea to provide your DTO definitions with a `default` value.  This value is merged with any 
provided input when instantiating your DTO instance.  The default value is especially helpful when your schema 
defines "required" parameters.

```php
<?php
class MyObject extends \Dto\Dto
{
    protected $schema = [
        'type' => 'object',
        'properties' => [
            'foo' => ['type' => 'string'],
            'bar' => ['type' => 'string']
        ],
        'default' => [
            'foo' => '',
            'bar' => ''
        ],
        'required' => ['foo', 'bar']
    ];
    
}
```