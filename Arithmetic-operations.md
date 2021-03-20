# 1. Arithmetic operations
An arithmetic operation in lisp consists of a list, in which are multiple elements. The first element in such a list is always an _operator_. After that, there are as many operands as you want. Arithmetic operations only work with numeric operands. Bear that in mind. An example might be: `(+ 13 5)`, which translates to _13 + 5_.

You can add another operand, such as `(+ 13 5 -7)` (translates to _13 + 5 + (-5)_), and so on.


If you want to encapsulate operations, just add another list inside the operation: `(+ 13 5 (* 2 10) -7)`, which translates to _13 + 5 + (2 * 10) + (-7)_. As explained, operations like these can be encapsulated.

The value, which is returned by such operations is used in a source code. You can print such an operation and so on. Here are a few examples:
### Bind result to variable:
```lisp
1 | (defun main () (
2 |     (var A)
3 |     (setf A (+ 13 5)) ;Sets the value of A to the result of 13 + 5.
4 | ))
```
### Print result:
```lisp
1 | (defun main () (
2 |     (princ (* 8 2 5)) ;Prints the result of 8 * 2 * 5.
3 | ))
```
### Use in a condition:
```lisp
1 | (defun main () (
2 |     (if (> (- 8 2) 3) ( ;Checks wheter the result of 8 - 2 is more than 3.
3 |         (princ "Condition is true") ;Statement is executed if condition is true.
4 |     ))
5 | ))
```

# 2. List of arithmetic operators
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
[Previous page](https://github.com/ChosenChris/LispInterpreter/wiki/General-information-about-the-Lisp-syntax)
|
[Home](https://github.com/ChosenChris/LispInterpreter/wiki)
|
[Next page](https://github.com/ChosenChris/LispInterpreter/wiki/Boolean-operations)