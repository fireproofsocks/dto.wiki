# Meta Data

Meta data in your DTO objects provides detailed definitions about what your data should look like.

## Auto-detection 

As you may have gleaned from the [Getting Started](Home) page, the default values you provide to your `$template` array will trigger your DTO to filter values to that type.  This happens because the DTO class will automatically generate meta data about your template properties if none exists.  

In other words, this:

```
<?php
class Book extends \Dto\Dto
{
    protected $template = [
        'title' => 'Default Title Here',
        'pages' => 0,
        'hardcover' => true,
        'price' => 19.99
    ];
}
```

Is really equivalent to this:

```
<?php
class Book extends \Dto\Dto
{
    protected $template = [
        'title' => 'Default Title Here',        
        'pages' => 0,                           
        'hardcover' => true,
        'price' => 19.99     
    ];
    
    protected $meta = [
        'title' => [
            'type' => 'scalar'
        ],
        'pages' => [
            'type' => 'integer'
        ],                           
        'hardcover' => [
            'type' => 'boolean'
        ],
        'hardcover' => [
            'type' => 'float'
        ]
    ];
}
```
 _* Some data omitted to highlight the "type" values_ 


## Meta Definitions Use Dot Notation

DTOs work most easily when your objects have simple properties.  If your object template describes a deeper data structure, your meta data will need to use dot notation to reference the deeper data. 
