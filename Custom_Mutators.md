# Custom Mutators

When you want to filter data before it is stored in your DTO, you can use a [mutator method](https://en.wikipedia.org/wiki/Mutator_method) to inspect and modify the value before it is set.  I felt that the name "mutator" more accurately describes the role these functions play: they filter data and return a value, they do not store it on the object.  

Mutator methods represent one of the rare cases where it makes sense to add methods to your DTO.  There are two types of mutators: field-level and type-level mutators.

- **Field-Level Mutator**: modify values being stored in one specific field, e.g. "first_name"
- **Type-Level Mutator**: modify values being stored in any instance of a field-type, e.g. "phone" (could apply to home phone, business phone, cell phone, or any other field declared as type "phone").

## Function Signature

The function signature for mutators is the same for both field-level and type-level mutators:

> `mixed` mutatorFunction(_mixed_ `$value`, _string_ `$index`, array `$meta`)

**Input**

- `$value` (_mixed_) the value to be inspected or modified
- `$index` (_string_) dot-notation representing the location on the object being addressed
- `$meta` (_array_) an array from your DTO containing the meta definition information for the field at the location defined by the `$index`

**Output**

The output of a custom mutator is up to you and what is appropriate for the field(s) in question.  The only limits are that the value must be one of the following:

- a scalar (string, boolean, integer, or float)
- a PHP array (i.e. an array or an associative array aka a hash)
- a stdClass object
- a DTO object

No other values will be tolerated.
 
## Throwing Exceptions

If the value you are mutating is not acceptable for persisting to your DTO object, _throw an exception_.  If your DTO has extended the `Dto\Dto` class, the exception will be caught and the operation will be ignored: the value will not be stored in the underlying ArrayObject.  If your DTO has extended the `Dto\DtoStrict` class, the exception will be thrown and code execution will be halted.
 
-----------------------

## Field Level Mutators

Use a field-level mutator when you have one specific field whose values you want to filter.  Each field can define its own callback for filtering input data, something similar to [mutator functions in Laravel](https://laravel.com/docs/5.1/eloquent-mutators).

You define a field's mutator method in its meta data using the "mutator" key to define the name of a method available to your DTO.

```
<?php
require_once 'vendor/autoload.php';

class ProductDto extends \Dto\Dto
{
    protected $template = [
        'sku' => '',
    ];

    protected $meta = [
        'sku' => [
            'mutator' => 'mutateSku'  // define a method name
        ]
    ];

    protected function mutateSku($value, $index, array $meta = []) {
        return strtoupper($value);
    }
}

$product = new ProductDto();
$product->sku = 'xsf-47-b';

print $product->sku;  // prints XSF-47-B
```

> REMEMBER: there is a limitation that the mutator value must be a method on your DTO. 

> NOTE: PHP's function names are not case-sensitive, but it's a good idea to keep your code consistent.


## Type Level Mutators

Use a type-level mutator if you want to inspect/modifiy _all_ fields of a custom type.  The name of the mutator method is not defined in your meta data, it is based on the name of the data type following the pattern:
 
> method name = `mutateType{$type}`


```
class ContactDto extends \Dto\Dto
{
    protected $template = [
        'home_phone' => null,
        'cell_phone' => null,
    ];

    protected $meta = [
        'home_phone' => ['type' => 'phone', 'nullable' => true],
        'cell_phone' => ['type' => 'phone', 'nullable' => true],
    ];

    protected function mutateTypePhone($value, $index, array $meta = []) {
        if(preg_match("/^[0-9]{3}-[0-9]{3}-[0-9]{4}$/", $value)) {
            return $value; // number is in a valid format 000-000-0000
        }
        throw new \Exception('Invalid phone number');
    }
}

$contact = new ContactDto();
$contact->home_phone = '888-888-8888';
$contact->cell_phone = '1-800-321'; // invalid! Ignored!

var_dump($contact->toArray());
/*
Outputs:
array(2) {
  ["home_phone"]=>
  string(12) "888-888-8888"
  ["cell_phone"]=>
  NULL
}
*/
```

## A Warning About Default Values

You must take care when using custom mutators that the default value you supply will pass validation.  Otherwise, the field can never be persisted into the underlying ArrayObject.  Consider the above example using phone numbers: the example works only because the fields are marked as nullable and the default value is a null.  Consider the following variation where the phone fields are _not_ nullable and their default values are empty strings.

```
class ContactDto extends \Dto\Dto
{
    protected $template = [
        'home_phone' => '',
        'cell_phone' => '',
    ];

    protected $meta = [
        'home_phone' => ['type' => 'phone'],
        'cell_phone' => ['type' => 'phone'],
    ];

    protected function mutateTypePhone($value, $index, array $meta = []) {
        if(preg_match("/^[0-9]{3}-[0-9]{3}-[0-9]{4}$/", $value)) {
            return $value; // number is in a valid format 000-000-0000
        }
        throw new \Exception('Invalid phone number');
    }
}

$contact = new ContactDto();
$contact->home_phone = '888-888-8888';
$contact->cell_phone = '1-800-321'; // invalid!

var_dump($contact->toArray());

/*
Outputs:
array(`) {
  ["home_phone"]=>
  string(12) "888-888-8888"
}
*/
```

Whoops!  The "cell_phone" field never gets properly created because its mutator method never encounters a valid value, so nothing is ever persisted into the underlying ArrayObject.  The behavior is more glaring if your object extends the `Dto\DtoStrict` class because the exception is not silently handled.

In order to fix this problem, we need to test for a valid default value and return it from inside our custom mutator method. 

```
protected function mutateTypePhone($value, $index, array $meta = []) {
    // The default value must not throw an exception
    if (empty($value)) {
        return '';
    }
    // ... etc ...
```        

With that modification, the field will be persisted with the (valid) default value, even if invalid data is encountered after instantation:

```
var_dump($contact->toArray());
/*
Outputs:
array(`) {
  ["home_phone"]=>
  string(12) "888-888-8888"
  ["cell_phone"]=>
  string(0) ""
}
*/
```

This behavior may seem strange, but it is by design: the default values in your data template are subject to the same rules defined in your meta definitions.

----------

## Internal Mutators

You can override the DTO internal [Mutator Methods](Mutators) if you want to categorically alter how a specific data type is handled.

