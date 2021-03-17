# Syntax
Expressions in lisp are usually simple lists which contain multiple elements. Normally the first element in any list that represents an expression is a keyword (more on that later) or an operator (more on that later as well). After the specific keyword, there are multiple other elements that vary from case to case.

A simple lisp code might look like this:
```lisp
(var A)    ;Declare a new variable with the name A.
(setf A 5) ;Set the value of A to 5.
(princ A)  ;Print the value of A.
```
***