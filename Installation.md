# Requirements

- PHP 5.5.9 or greater (requires namespace and closure support)

HHVM is currently not fully supported -- some tests fail on those machines and more debugging is required.

# Installation

Installation is best left to [Composer](https://getcomposer.org/). 

Inside of `composer.json` specify the following (substitute a specific version number from [Packagist](https://packagist.org/packages/dto/dto) if necessary):

```
{
  "require": {
    "dto/dto": "dev-master"
  }
}
```

Or you can issue the command: `composer require dto/dto` and the latest stable version will be added to your `composer.json` file for you.

# Run Tests

If you're the testing type, you can run [PHPUnit](https://phpunit.de/) on the tests directory to verify that the package is working in your environment.

Read through the [Home](Getting Started) page to get up to speed on using DTOs.