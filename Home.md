This lisp interpreter can interpret simple source code that is written in the programming lisp. Although this "lisp" is a somewhat adapted and simplified version of many other dialects.

# Syntax
Expressions in lisp are usually simple lists which contain multiple elements. Normally the first element in any list that represents an expression is a keyword (more on that later) or an operator (more on that later as well). After the specific keyword, there are multiple other elements that vary from case to case. A simple lisp code might look like this:
```lisp
(var A)    ;Declare a new variable with the name A.
(setf A 5) ;Set the value of A to 5.
(princ A)  ;Print the value of A.
```
***

## Keywords
Currently, there are a variety of keywords in place that are useable with my interpreter.
### The keyword "var"
The keyword `var` is used to **declare a new variable**. After this keyword, there is exactly one other element in the list, which represents the name of the variable. The name can be anything. However, the name should ever start with a letter (and not e.g. a number). The value of any variable is 0.00 until it is changed. Variables in lisp do not have a datatype, so you can store numbers, strings, booleans etc. in them.
```lisp
(var PI) ;Declare a new variable with the name "PI".
```

### The keyword "setf"
The keyword `setf` is used **to change (or set) the value of a variable**. After this keyword, there two other elements in the list, which represents the name of the variable which is supposed to be changed, and the value to which the variable should be changed. Bear in mind that the variable has to be declared (through the use of `var`) before it can be used.
The variable can be changed to
- a number (e.g. `3.1415`)
- a string (e.g. `"this variable represents pi"`)
- a boolean (e.g. `NIL`)
- the value of another variable (e.g. `ANOTHER_VARIABLE`)
- the result of an arithmetic operation (e.g. `(+ 13 5)`)
An example might be:
```lisp
(var PI)         ;Declare a new variable with the name "PI".
(setf PI 3.1415) ;Set the value of PI to 3.1414.
```

### The keywords "princ" and "princln"
These keywords are used to **print an element in the console**. There is one more element in the list besides the keyword. This element is printed into the console. The difference between `princ` and `princln` is the following: "princ" just prints the element while "princln" adds a new line afterwards.
There are multiple elements that can be printed:
- a number (e.g. `3.1415`)
- a string (e.g. `"this text is printed"`)
- a boolean (e.g. `T`)
- the value of a variable (e.g. `PI`)
- the result of an arithmetic operation (e.g. `(+ 13 5)`)
An example might be:
```lisp
(var PI)                           ;Declare a new variable with the name "PI".
(setf PI 3.1415)                   ;Set the value of PI to 3.1414.
(princ "The value of PI equals: ") ;Print the String.
(princln PI)                       ;Print the value of PI.
```

### The keyword "scan"
The keyword `scan` is used to **scan the user's input** and store it in a variable. There is one other element in the list, which represents the variable name in which the user's input should be stored. The interpreter starts to scan the user's input when the keyword "scan" is found in the source code and finishes scanning after the user presses the ENTER-button.
An example might be:
```lisp
(var INPUT)            ;Declare a new variable with the name "PI".
(scan INPU)            ;Set the value of PI to 3.1414.
(princ "User input: ") ;Print the String.
(princln INPUT)        ;Print the value of PI.
```

### The keyword "if"
The keyword `if` is used for an **if-statement**. There are two more elements in the list. The second element represents a boolean comparison (e.g. `(< PI 5)`; more on that later) and the third element contains a list in which all expressions are located that are supposed to be executed if the condition is _true_.
An example might be:
```lisp
(var VARIABLE)
(setf VARIABLE 2)
(if (< VARIABLE 5) ( ;Condition checks wheter the value of VARIABLE is less than 5.
    (princ "The value of the VARIABLE is less than 5.") ;Expression is executed if condition is true.
))
```
If-statements can be encapsulated. Bear in mind that variables, which are created inside an if-statement are available even after the statement is executed. There are only global variables in my interpreter.

### The keyword "while"
The keyword `while` is used for an **while-lpp**. There are two more elements in the list. The second element represents the condition that is evaluated before every iteration of the expressions, which are located in the third position. If the condition is _true_, the expressions are executed. After this, the condition is evaluated again. Only if the conditions returns the value _false_ (or _NIL_ in lisp), the expressions are no longer executed.
An example might be:
```lisp
(var VARIABLE)
(while (< VARIABLE 5) ( ;Condition checks wheter the value of VARIABLE is less than 5.
    (princ "iteration: ")
    (princln VARIABLE)
    (setf VARIABLE (+ VARIABLE 1)) ;Count the VARIABLE up.
))
```
***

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