# Requirements

- PHP 5.5.9 or greater (requires namespace and closure support)
- The `DateTime` class must be available.

See the [Travis CI](https://travis-ci.org/fireproofsocks/dto) report to see if the build passed on your environment.

# Installation

Installation is best left to [Composer](https://getcomposer.org/).  From the command line, issue the command: `composer 
require dto/dto` and the latest stable version will be added to your `composer.json` file for you.

If desired, you may indicate a specific version inside of your project's `composer.json`. 
Check [Packagist](https://packagist.org/packages/dto/dto) for specific version numbers, e.g. 

```
{
  "require": {
    "dto/dto": "dev-master"
  }
}
```

# Run Tests

To verify that everything is working inside of your specific environment, you can run [PHPUnit](https://phpunit.de/) 
on the DTO package's `tests/` directory.
