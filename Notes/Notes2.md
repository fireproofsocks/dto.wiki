```php
class MyArrayObject extends ArrayObject
{
    public function __get($index)
    {
        print __FUNCTION__ . "\n";
        return parent::offsetGet($index);
    }

    public function __set($index, $newval)
    {
        print __FUNCTION__ . "\n";
        parent::offsetSet($index, $newval);
    }

    public function offsetGet($index)
    {
        print __FUNCTION__ . "\n";
        return parent::offsetGet($index);
    }

    public function offsetSet($index, $newval)
    {
        print __FUNCTION__ . "\n";
        parent::offsetSet($index, $newval);
    }
}


$o = new MyArrayObject();

$o->a = 'apple'; // Triggers __set
$o['b'] = 'boy'; // Triggers offsetSet
$o->c['d'] = 'e'; // Triggers __get (!!!)
$o['f']->g = 'h'; // Warning: Creating default object from empty value
```