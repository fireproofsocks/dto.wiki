# Custom Exception Handling

By default, the DTO class will silently ignore attempts to set values on it that are not allowed.  Technically, what that means is that the DTO will ignore some types of exceptions and allow others to be thrown. 


From the regular `Dto\Dto` class:

```
protected function handleException(\Exception $e, $index, $value)
{
    if ($e instanceof InvalidDataTypeException) {
        throw $e;
    }
}
```

Compare that to the implementation of the same method in the `Dto\DtoStrict` class (which extends `Dto\Dto` and overrides this one function):

```

/**
 * @param \Exception $e
 * @param string $index the location being written to
 * @param mixed $value the problematic value
 * @throws \Exception
 */
protected function handleException(\Exception $e, $index, $value) 
{
    throw $e;
}
```

Creating your own logic around which exceptions or indexes are suppressed or logged is as simple as extending the `Dto\Dto` class and overriding the `handleException` method.  Consider adding logging:

```
<?php
class MyDto extends \Dto\Dto
{
    protected function handleException(\Exception $e, $index, $value)
    {
        if ($e instanceof InvalidDataTypeException) {
            throw $e;
        }
        error_log('Failed to write data to location '. $index.' - invalid value: '.print_r($value, true));
    }

}
```

You may want to "listen" for your own custom exceptions thrown by your [Custom Mutators](Custom_Mutators).

A word of warning: the PHP `ArrayObject` class has behavior that is not common or expected in the PHP world, e.g. referencing `$this` as an array (`$this['what-what']`), so you can land yourself in a world of headaches if you try to add in the usual class variables.

Another note is that the DTO class relies heavily on its constructor: any nested data in your template will spawn children DTO objects that are dynamically defined by injecting subsets of the parent's template- and meta- data into their constructors, so modifying the `__construct` function can be touchy.  For example, if you wanted to inject an instance of your logging service into your DTO constructor, consider resolving the instance from the `handleException` method instead, just to stay clear of some of the other moving parts.
 
The conveniences offered by the DTO class outweighed these challenges posed to standard PHP development, but the interface and methodology could be changed in future versions to accommodate more standard development practices when it comes to extending parent classes.