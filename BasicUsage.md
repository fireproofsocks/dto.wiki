# Basic Usage

### Accessor

Out of the box, you can use an instance of the `Dto` class to normalize an object or array for "agnostic" access.  How many times has your code failed because you wrote something in array notation when object notation was required?  Have a look at the following code snippet to see what we mean by data access that is "agnostic".

```
$D = new \Dto\Dto();
// Set as an array
$D['cousin']['firstname'] = 'Lurch';
// Get as an object
print $D->cousin->firstname; // prints 'Lurch' 

// Or Vice Versa:
// Set as an object
$D->cousin->firstname = 'Fester';
// Read as an array
print $D['cousin']['firstname']; // prints 'Fester'
```

Data normalization makes it easier to set and get your data without worrying about whether some nodes were arrays or objects.  In practice, this means it's easier to serialize and unserialze your data (e.g. for caching operations) since you can always use `json_encode` and `json_decode` when you do not need to be concerned about the specific object types.
 
