# Frequently Asked Questions (FAQ)

## What is a DTO?

A Data Transfer Object (DTO) is an object used to pass structured data between layers in your application.  A DTO is concerned 
mostly with _structure_ and enforcing loose data types -- it usually does not have behavior.  Using them can help make your apps cleaner and make accessing data more consistent, e.g. by eliminating the need for excessive conditionals like `isset()`, `empty()`, `is_array()`, etc.

This class seeks to simplify object definitions and structure by providing an easy way to define an object's allowed attributes and a type-agnostic interface for getting or setting them (array or object notation is allowed).  At its heart a DTO puts a structure around PHP's `ArrayObject` storage so you can define a default set of values and employ simple gate-keeping for enforcing your object's structure.

DTOs offer a great way of enforcing a "contract" of sorts between layers of your application.  Instead of passing your view layer just any array, you can define a DTO and use type-hinting to ensure that your views will always have the data attributes they need. 

This DTO package was inspired by the [JSON Schema](http://json-schema.org/) specification which allows you to describe the format of your JSON objects.

## Why Should I Use a DTO?

You can, of course, create your own regular PHP classes to define your objects and define your own getters and setters to 
enforce the allowed data types.  Using a DTO, however, has a couple advantages:

- Agnostic Access: because it's an `ArrayObject`, you can access your DTO properties as an array (e.g. `$dto['my']['key']`) or as an object (e.g. `$dto->my->key`) or even using dot notation (e.g. `$dto->get('my.key')`).
- Speed: creating a DTO object is faster than manually creating regular classes and enforcing data types.
- Configuration based properties: sometimes you need an object's properties to be defined based on configuration.  You can inject a DTO's template data and its meta descriptions into its constructor, so you can define its properties separately from the object.
