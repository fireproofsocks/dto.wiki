# Email Address

Storing an email address can be stored as a string with the "format" set to "email":

```php
<?php
class Email extends \Dto\Dto
{
    protected $schema = [
        'type' => 'string',
        'format' => 'email'
    ];
}

$email = new Email('somebody@test.com');
// or
$email->hydrate('somebody+else@test.com');
print $email;
print $email->toScalar();
```

Validation occurs when the instance is hydrated, so you can't fill it with a bad email address.

```php
// Exception is thrown:
$email = new Email('not an email address!');
```

The built-in email validator merely examines the format of the string: it does not magically check whether the email 
address is active or whether the hostname exists.


See the page on [String] types for more information on types of strings.


## Alternatives

You can also use the "pattern" keyword to use your own regular expression.  This might be useful if you want to 
filter email addresses to be only from a certain domain.  Consider this schema:

```php
<?php
class EmailRestricted extends \Dto\Dto
{
    protected $schema = [
        'type' => 'string',
        'format' => 'email',
        'pattern' => '@mydomain\.com$',
    ];
}
```

This more restrictive schema will require not only that input is a valid email address, the "pattern" regex will 
check that it matches a specific domain.  See the [String](String) page for more examples of regex patterns.