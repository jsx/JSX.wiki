This page explains the built-in types of JSX.

## Primitive Types

* boolean
* number
* string
* (int)

Primitive types are non-nullable.
'Int' exists as a type, but would be equal to or slower than using 'number' (the definition of 'int' is: guaranteed to hold a 'number' without fractional part between -2^31 to 2^31-1, would never become +-NaN but may become +-Infinity).

## Nullable primitive types

* Nullable.&lt;boolean>
* Nullable.&lt;number>
* Nullable.&lt;string>
* (Nullable.&lt;int>)

They are returned by [] operators of Array.&lt;primitive_type> and Map.&lt;primitive_type>.

## Object Types

* Object
* Array.&lt;T>
* Map.&lt;T>
* JSX

Objects types are nullable.

## Variant Type

* variant

A variant can hold any type of data (including null).  To use the data, explicit cast to other data types is necessary.