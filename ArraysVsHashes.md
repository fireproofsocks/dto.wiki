# Arrays vs. Hashes

PHP is sometimes ridiculed for not having a mature or proper array implementation.  Instead its arrays are associative arrays (i.e. hashes) with consecutive integer keys.  `print_r()` illuminates this fundamental reality:

```
$x = ['a', 'b', 'c'];
print_r($x);

// Outputs:
Array
(
    [0] => a
    [1] => b
    [2] => c
)
```

The DTO class helps enforce a distinction between a true array (where there shouldn't be a key) and a hash.