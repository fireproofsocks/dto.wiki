# Frequently Asked Questions (FAQ)

## What is a DTO?

A Data Transfer Object (DTO) is used to pass typed-data between layers in your application.  A DTO is concerned 
with _structure_: it should not implement _behavior_.  Think of Java's "Plain Old Objects", or Go's "struct" objects.  
Using them can help make your apps cleaner and make accessing data more consistent, e.g. by eliminating the need for 
excessive conditionals like `isset()`, `empty()`, `is_array()`, etc.

This package seeks to simplify object definitions and structure by providing an easy way to define an object's allowed 
attributes and a type-agnostic interface for getting or setting them (array or object notation is allowed).  At its heart a DTO puts a structure around PHP's `ArrayObject` storage so you can define a default set of values and employ simple gate-keeping for enforcing your object's structure.

DTOs offer a great way of enforcing a "contract" of sorts between layers of your application.  Instead of passing your view layer just any array, you can define a DTO and use type-hinting to ensure that your views will always have the data attributes they need. 

This DTO package was inspired by the [JSON Schema](http://json-schema.org/) specification which allows you to describe the format of your JSON objects.

## What is JSON Schema?

(JSON Schema)[http://json-schema.org/] is a vocabulary that allows you to annotate and validate JSON documents.  For 
this package, we are using it to _define_ object structure.  Instead of defining objects and properties with 
handwritten getters and setters and validation and type-checking manually using PHP, we can use the JSON Schema to 
describe our objects and take advantage of its language-agnostic specification.