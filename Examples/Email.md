# Email Address

```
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