# Ambiguous Hashes

Sometimes we don't know exactly which properties our object will have.  It may seem antithetical to the DTO's purpose of normalizing object structure, but there are plenty of real-world scenarios where our data structure cannot be defined ahead of time.

Consider an example of a blog post that may have an arbitrary number of custom fields (think WordPress):

```
class BlogPostDto extends \Dto\Dto
{
    protected $template = [
        'title' => '',
        'content' => '',
        'custom_fields' => []
    ];

    protected $meta = [
        'title' => ['type' => 'string'],
        'content' => ['type' => 'string'],
        'custom_fields' => [
            'type' => 'hash',
            'values' => ['type' => 'string']
        ]
    ];
}

$post = new BlogPostDto();
$post->title = 'New Film Released!';
$post->content = 'The story...';
$post->custom_fields->release_date = 'Next Saturday';

print_r($post->toArray());

/*
Output:
Array
(
    [title] => New Film Released!
    [content] => The story...
    [custom_fields] => Array
        (
            [release_date] => Next Saturday
        )

)
*/
```

A couple things to point out here: **any empty arrays in your data template are ambiguous unless you lock them down with some meta data.**  In the above example, we have restricted all the custom_field values to strings.  If you don't define any default data in your data template and you don't have any meta definitions to describe your data, you end up in a free-for-all.  That may be what you want (take a look at the [Bare Bones](Bare_Bones) examples), but in many cases, you want to maintain _some_ control. 


## Partially Ambiguous

Another scenario that comes up is that you know _some_ of the data properties ahead of time, but you want to allow for others.  In the following example, we assume that our receipt will always have at least one item for a "flat_rate_fee", but we are expecting an arbitrary number of other unknown items.


```
class ReceiptDto extends \Dto\Dto
{
    protected $template = [
        'items' => [
            'flat_rate_fee' => 5.00,
        ],
        'total' => 0.00,
    ];

    protected $meta = [
        'items' => [
            'type' => 'hash',
            'values' => ['type' => 'float'],
            'ambiguous' => true
        ],
        'total' => ['type' => 'float']
    ];
}

$receipt = new ReceiptDto();

// loop over some data perhaps?
$receipt->items->tshirt = 19.99;
$receipt->items->cap = 15.12;
$receipt->items->pants = 49.00;

$receipt->total = 89.11;
print_r($receipt->toArray());

/*
Outputs:
Array
(
    [items] => Array
        (
            [flat_rate_fee] => 5
            [tshirt] => 19.99
            [cap] => 15.12
            [pants] => 49
        )

    [total] => 89.11
)
*/
```

The trick to this behavior is setting `'ambiguous' => true` in the meta definition of the parent node.  Without it, the DTO will only allow defined values to be updated (i.e. only the "flat_rate_fee" value could be modified).  Because our data template defines a child inside the "items" parent node, it effectively "closes" the node for any other ad hoc attributes.  So the way to hold that door open is using the "ambiguous" attribute.
