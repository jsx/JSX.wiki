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
|x == y|_boolean_|_boolean_, _number_, _int_, _string_, _Boolean_, _Number_, _String_, _Object_||
|x != y|_boolean_|_boolean_, _number_, _int_, _string_, _Boolean_, _Number_, _String_, _Object_||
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
