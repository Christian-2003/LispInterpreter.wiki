This lisp interpreter can interpret simple source code that is written in the programming lisp. Although this "lisp" is a somewhat adapted and simplified version of many other dialects.


## Arithmetic operations
An arithmetic operation in lisp consists of a list, in which are multiple elements. The first element in such a list is always an _operator_. After that, there are as many operands as you want. Arithmetic operations only work with numeric operands. Bear that in mind. An example might be: `(+ 13 5)`, which translates to _13 + 5_. You can add another operand, such as `(+ 13 5 -7)` (translates to _13 + 5 + (-5)_), and so on.
If you want to encapsulate operations, just add another list inside the operation: `(+ 13 5 (* 2 10) -7)`, which translates to _13 + 5 + (2 * 10) + (-7)_. As explained, operations like these can be encapsulated.

The value, which is returned by such operations is used in a source code. You can print such an operation and so on. Here are a few examples:
```lisp
;Bind result to variable:
(var A)
(setf A (+ 13 5))

;Print result:
(princ (* 8 2 5))

;Use in a condition:
(if (> (- 8 2) 3) (
    (princ "Condition is true")
))
```

Currently, there are a total of four operators, which can be used in arithmetic operations:

### The operator "+"
The operator `+` is used to **add** multiple values.
An example might be: `(+ 4 7)`, which translates to _4 + 7_.

### The operator "-"
The operator `-` is used to **subtract** multiple values.
An example might be: `(- 22 6 2 )`, which translates to _22 - 6 - 2_.

### The operator "*"
The operator `*` is used to **multiply** multiple values.
An example might be: `(* 9 9)`, which translates to _9 * 9_.

### The operator "/"
The operator `/` is used to **divide** multiple values.
An example might be: `(/ 32 2 4)`, which translates to _32 / 2 / 4_.
***

## boolean comparison
_>>>TODO: boolean comparison<<<_