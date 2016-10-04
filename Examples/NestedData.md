# Nested Data


## Accessor

Out of the box, you can use an instance of the `Dto` class to normalize an object or array for "agnostic" access. 

```
$D = new \Dto\Dto();
$D['cousin']['firstname'] = 'Lurch'; // Set as an array
$Lurch = $D->cousin->firstname; // Get as an object
