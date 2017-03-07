# Type-Casting

For convenience, DTOs perform type-casting operations when possible.  When is it possible?  When your schema defines 
a single "type" keyword.  Type-casting is not possible when your schema defines an array of allowed types (e.g. see 
[Nullable](Nullable)).

The functionality behind type-casting relies (mostly) on the PHP internals.  If you are not familiar, here are some of 
the highlights.

## integer

- `"123"` --> `123`
- `"123abcd"` --> `123`
- `true` --> `1`
- `false` --> `0`
- `45.67` --> `45`

## number

## string

`123` --> `"123"`

## boolean

## object

## array

## null

_Everything type-cast to null becomes null.