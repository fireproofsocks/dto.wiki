# Boolean

Boolean values are straightforward without any options.

```php
<?php 
class MyBoolean
{
    protected $schema = [
        'type' => 'boolean'
    ];
}

$myBoolean = new MyBoolean(true);

var_dump($myBoolean->toScalar()); // TRUE
?>
```

As with other data types, if the "type" is singular (and not an array of types), values will be type-cast to boolean.

```php
$myBoolean->hydrate('Some string'); // type-cast to true
$myBoolean->hydrate(0); // type-cast to false
```