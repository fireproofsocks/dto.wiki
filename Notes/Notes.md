# Notes on ArrayObject

Since the ArrayObject class is a bit tricky, here are some notes from little research tests.

```php
class MyArrayObject extends \ArrayObject
{
    private $a = 'Private vars not in the storage array';
    protected $b = 'Protected vars not in the storage array.';
    public $c = 'Public vars not in the storage array.';
}

$d = new MyArrayObject();

$d->x = 'this does not end up in the array';
$d['y'] = 'this DOES end up in the array';

$d->offsetSet('z', 'booya... in the array');
print_r($d);

print_r((array) $d);
```

Outputs:

```php
MyArrayObject Object
(
    [a:MyArrayObject:private] => Private vars not in the storage array
    [b:protected] => Protected vars not in the storage array.
    [c] => Public vars not in the storage array.
    [x] => this does not end up in the array
    [storage:ArrayObject:private] => Array
        (
            [y] => this DOES end up in the array
            [z] => booya... in the array
        )

)
Array
(
    [y] => this DOES end up in the array
    [z] => booya... in the array
)
```