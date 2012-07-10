The operators of JSX are the same to those in JavaScript (ECMA-262 3rd edition) except for the following changes.

* types of the operands accepted by the operators are more restrictive
* logical operators (&& ||) return boolean
* binary _?:_ operator has been introduced (to cover the use of || in JavaScript to return non-boolean values)
* introduction of the _as_ operator
* _delete_ is a statement instead of an operator
* a wrapper object (Boolean, Number, String) cannot become a left-hand-side expression

The table below lists the operators supported by JSX.

### List of Operators by Precedence

|Operator|Returned Type|Operand Type(s)|Note|
|--------|-------------|---------------|-----|
|(x)|typeof x||grouping operator|
|(...)|returned type of the called function||function call|
|x.property|typeof x.property|x:_Object_||
|array[index]|Nullable.&lt;T>|array: Array.&lt;T>, index: _number_||
|map[key]|Nullable.&lt;T>|map: Map.&lt;T>, key: _string_||
|x++|typeof x|_number_ or _int_||
|x--|typeof x|_number_ or _int_||
|x instanceof y|_boolean_|x: _Object_, y: _Class_, _Interface_, _Mixin_||
|x as type|type||cast operator|
|x as &#95;&#95;noconvert&#95;&#95; type|type||cast operator (without run-time type check)|
|++x|typeof x|_number_ or _int_||
|--x|typeof x|_number_ or _int_||
|+x|typeof x|_number_ or _int_||
|-x|typeof x|_number_ or _int_||
|~x|_int_|_number_ or _int_||
|! x|_boolean_|any||
|typeof x|_boolean_|_variant_||
|x * y|_number_ or _int_|_number_, _int_, _Number_|_int_ is returned if both operands are _int_|
|x / y|_number_ or _int_|_number_, _int_, _Number_|_int_ is returned if both operands are _int_|
|x % y|_number_|_number_, _int_, _Number_||
|x + y|_string_|_string_ or _String_||
|x + y|_number_ or _int_|_number_, _int_, _Number_|_int_ is returned if both operands are _int_|
|x - y|_number_ or _int_|_number_, _int_, _Number_|_int_ is returned if both operands are _int_|
|x &lt;&lt; y|_int_|_number_, _int_, _Number_||
|x >> y|_int_|_number_, _int_, _Number_||
|x >>> y|_int_|_number_, _int_, _Number_||
|x &lt; y|_boolean_|_number_, _int_, _string_, _Number_, _String_||
|x &lt;= y|_boolean_|_number_, _int_, _string_, _Number_, _String_||
|x > y|_boolean_|_number_, _int_, _string_, _Number_, _String_||
|x >= y|_boolean_|_number_, _int_, _string_, _Number_, _String_||
|x in y|_boolean_|x: _string_, y: Map.&lt;T>||
|x == y|_boolean_|_boolean_, _number_, _int_, _string_, _Object_||
|x != y|_boolean_|_boolean_, _number_, _int_, _string_, _Object_||
|x & y|_int_|_number_, _int_, _Number_||
|x ^ y|_int_|_number_, _int_, _Number_||
|x &#124; y|_int_|_number_, _int_, _Number_||
|x && y|_boolean_|any||
|x &#124;&#124; y|_boolean_|any||
|x ? y : z|typeof y||returned types of y and z should be equal|
|x ?: y|typeof x||returned types of x and y should be equal|
|x = y|typeof x||type of y should be convertible to type of x|
|x _op_= y|typeof x|same as _op_, except that x cannot be a wrapper object|_op_ can be any of: * / % + - &lt;&lt; >> >>> & ^ &#124;|
|x, y|typeof y|||

## _As_ Operator

The _as_ operator is used for: conversion between primitive types (including Nullable and variant), down-casting of object types.

The conversion rules between primitive types are defined as follows.  If the source type is a Nullable type and if the value is null, a run-time exception is raised under debug builds.  The behavior is unspecified for release builds.

The result of conversion from a variant type depends on the result of the _typeof_ operator applied to the variant.

Down-casting of an object type returns a reference to the casted object if successful, otherwise null.

### Conversion between Primitive Types using the _As_ Operator

|Source Type|Destination Type|Result|
|-----------|----------------|------|
|boolean|number|0 if false, 1 if true|
|boolean|int|same as above|
|boolean|string|"false" if false, "true" if true|
|number|boolean|false if 0 or NaN, otherwise true|
|number|int|fractional part is removed, becomes 0 if NaN, may get rounded to between -2<sup>31</sup> and 2<sup>31</sup>-1|
|number|string|converted to string representation|
|int|boolean|false if 0, otherwise true|
|int|number|converted to number of same value|
|int|string|converted to string representation|
|string|boolean|false if the string is empty, otherwise true|
|string|number|0 if the string is empty, a number if the string can be parsed as a string, otherwise NaN|
|string|int|equivalent to: _as number as int_|

### Conversion from Variant using the _As_ Operator

|Result of _typeof(variant)_|Destination Type|Result|
|---------------|----------------|------|
|"undefined"|boolean|false|
|"undefined"|number|NaN|
|"undefined"|int|0|
|"undefined"|string|"undefined"|
|"null"|boolean|false|
|"null"|number|0|
|"null"|int|0|
|"null"|string|"null"|
|"boolean"|any primitive type|equivalent to the result of: _boolean as type_|
|"number"|any primitive type|equivalent to the result of: _number as type_|
|"string"|any primitive type|equivalent to the result of: _string as type_|
|"object"|any primitive type|depends on the actual type of the value|
|"object"|any object type|reference to the object if the value is an object of the specified type, otherwise null|