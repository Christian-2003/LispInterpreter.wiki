# 1. Syntax
Source code in Lisp consists of multiple expressions which are written into lists.

Lists contain multiple elements and are sourrounded by normal parenthesis. A simple list might look like this: `(5 8 74)`. This list contains the elements _5_, _8_ and _74_, which in this case are all numbers.

In my Lisp interpreter, such source code is always written into functions. The interpreter searches the **main**-function. The main function always looks like this:
```lisp
1 | (defun main () (
2 |     (...)
3 | ))
```
### Explanaition
The list `(defun main () ((...)))` consists of exactly four elements:
- The keyword _defun_
- The function name _main_
- A list of parameters _()_
- A list of expressions _( (...) )_

The keyword _defun_ indicates that a new function is defined.

The element _main_ represents the function name. Every lisp program must have exactly one function which is called _main_.

The element _()_ contains all the parameters of a function. Because this function is the main-function, there are no parameters inside this list.

the element _( (...) )_ contains all the expressions inside this function. These expressions consists of lists as well.

***
[Previous page](https://github.com/ChosenChris/LispInterpreter/wiki)
|
[Home](https://github.com/ChosenChris/LispInterpreter/wiki)
|
[Next page](https://github.com/ChosenChris/LispInterpreter/wiki/Arithmetic-operations)