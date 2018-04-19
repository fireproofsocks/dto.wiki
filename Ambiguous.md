# Ambiguous Objects

Sometimes we don't know exactly which properties our object will have.  It may seem antithetical to the DTO's purpose of 
normalizing object structure, but there are plenty of scenarios where our data structure cannot be defined ahead of time.
We use the `additionalProperties` keyword to implement support for these "ambiguous" objects.

Consider an example of a blog post that may have an arbitrary number of custom fields (think WordPress):

```
class BlogPostDto extends \Dto\Dto
{
    protected $schema = [
        'type' => 'object',
        'properties' => [
            'title' => ['type' => 'string'],
            'content' => ['type' => 'string'],
            'custom_fields' => [
                'type' => 'object',
                'additionalProperties' => ['type' => 'string']
            ]
        ],
        'default' => [
             'custom_fields' => []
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
> **IMPORTANT:** It is important to define the `default` property in your schema when attempting to use nested objects, otherwise you will hit an error when property chaining, e.g. `Dto\Exceptions\InvalidKeyException: The key "custom_fields" does not exist in this DTO`

The `additionalProperties` keyword can be set to `false` to disallow any additional properties entirely.

It can be set to `true` to allow _any_ additional properties without qualifications.

It can be defined as a schema: any properties not covered by the `properties` or `patternProperties` will be 
validated against the schema defined in `additionalProperties`.