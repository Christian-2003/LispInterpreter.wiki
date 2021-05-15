# 1. Keywords:
Currently, there are a variety of keywords in place that are useable with my interpreter.

<br/>
<br/>
<br/>

## 1.1. The keyword `var`:
The keyword `var` is used to **declare a new variable**. After this keyword, there is exactly one other element in the list, which represents the name of the variable. The name can be anything. However, the name should ever start with a letter (and not e.g. a number). The value of any variable is 0.00 until it is changed. Variables in lisp do not have a datatype, so you can store numbers, strings, booleans etc. in them.
### An example might be:
```lisp
1 | (var PI) ;Declare a new variable with the name "PI".
```
Variables can be initialized when they are declared. For that, simply put a value (e.g. a String) in the next spot of the list.
### An example might be:
```lisp
1 | (var PI 3.1415) ;Declare a new variable with the name "PI" with a value of 3.1415.
```

<br/>
<br/>
<br/>

## 1.2. The keyword `setf`:
The keyword `setf` is used **to change (or set) the value of a variable**. After this keyword, there two other elements in the list, which represents the name of the variable which is supposed to be changed, and the value to which the variable should be changed. Bear in mind that the variable has to be declared (through the use of `var`) before it can be used.
The variable can be changed to
- a number (e.g. `3.1415`)
- a string (e.g. `"this variable represents pi"`)
- a boolean (e.g. `NIL`)
- the value of another variable (e.g. `ANOTHER_VARIABLE`)
- the result of an arithmetic operation (e.g. `(+ 13 5)`)
### An example might be:
```lisp
1 | (var PI)         ;Declare a new variable with the name "PI".
2 | (setf PI 3.1415) ;Set the value of PI to 3.1414.
```

<br/>
<br/>
<br/>

## 1.3. The keywords `princ` and `princln`:
These keywords are used to **print an element in the console**. There is one more element in the list besides the keyword. This element is printed into the console. The difference between `princ` and `princln` is the following: "princ" just prints the element while "princln" adds a new line afterwards.
There are multiple elements that can be printed:
- a number (e.g. `3.1415`)
- a string (e.g. `"this text is printed"`)
- a boolean (e.g. `T`)
- the value of a variable (e.g. `PI`)
- the result of an arithmetic operation (e.g. `(+ 13 5)`)
### An example might be:
```lisp
1 | (var PI)                           ;Declare a new variable with the name "PI".
2 | (setf PI 3.1415)                   ;Set the value of PI to 3.1414.
3 | (princ "The value of PI equals: ") ;Print the String.
4 | (princln PI)                       ;Print the value of PI.
```

<br/>
<br/>
<br/>

## 1.4. The keyword `scan`:
The keyword `scan` is used to **scan the user's input** and store it in a variable. There is one other element in the list, which represents the variable name in which the user's input should be stored. The interpreter starts to scan the user's input when the keyword "scan" is found in the source code and finishes scanning after the user presses the ENTER-button.
### An example might be:
```lisp
1 | (var INPUT)            ;Declare a new variable with the name "PI".
2 | (scan INPUT)            ;Set the value of PI to 3.1414.
3 | (princ "User input: ") ;Print the String.
4 | (princln INPUT)        ;Print the value of PI.
```

<br/>
<br/>
<br/>

## 1.5. The keyword `if`:
The keyword `if` is used for an **if-statement**. There are two more elements in the list. The second element represents a boolean comparison (e.g. `(< PI 5)`; more on that later) and the third element contains a list in which all expressions are located that are supposed to be executed if the condition is _true_.
### An example might be:
```lisp
1 | (var VARIABLE)
2 | (setf VARIABLE 2)
3 | (if (< VARIABLE 5) ( ;Condition checks wheter the value of VARIABLE is less than 5.
4 |     (princ "The value of the VARIABLE is less than 5.") ;Expression is executed if condition is true.
5 | ))
```
If-statements can be encapsulated.

If you want some expressions to be executed, if the condotion is not _true_, you can add another list of expressions to the end of the statement. These expressions will be executed if the condition is _false_.
### An example might be:
```lisp
1 | (var VARIABLE)
2 | (setf VARIABLE 7)
3 | (if (< VARIABLE 5) ( ;Condition checks wheter the value of VARIABLE is less than 5.
4 |     (princ "The value of the VARIABLE is less than 5.") ;Expression is executed if condition is true.
5 | ) (
6 |     (princ "The value of the VARIABLE is more than 5.") ;Expression is executed if condition is false.
7 | ))
```

<br/>
<br/>
<br/>

## 1.6. The keyword `while`:
The keyword `while` is used for an **while-loop**. There are two more elements in the list. The second element represents the condition that is evaluated before every iteration of the expressions, which are located in the third position. If the condition is _true_, the expressions are executed. After this, the condition is evaluated again. Only if the conditions returns the value _false_ (or _NIL_ in lisp), the expressions are no longer executed.
### An example might be:
```lisp
1 | (var VARIABLE)
2 | (while (< VARIABLE 5) ( ;Condition checks wheter the value of VARIABLE is less than 5.
3 |     (princ "iteration: ")
4 |     (princln VARIABLE)
5 |     (setf VARIABLE (+ VARIABLE 1)) ;Count the VARIABLE up.
6 | ))
```

<br/>
<br/>
<br/>

## 1.7. The keyword `defun`:
The keyword `defun` is used to **define a new function**. There are exactly three more elements in it's list. The second element represents the name of the function. The third element is a list which contains all parameters of this function. The fourth element is a list with all expressions of the function.
### An example might be:
```lisp
1 | (defun sum (a b) ( ;Declare a new function named "sum" with parameters a and b.
2 |     (var sum)
3 |     (setf sum (+ a b))
4 |     (return sum) ;Return the value of variable "sum".
5 | ))
```

<br/>
<br/>
<br/>

## 1.8. The keyword `return`:
The keyword `return` is used to **return a value of a function** at any point. There is exactly one more element in the list, which represents the value which should be returned.
### An example might be:
```lisp
1 | (defun mul (a b) ( ;Declare a new function named "mul" with parameters a and b.
2 |     (var mul)
3 |     (setf mul (* a b))
4 |     (return mul) ;Return the value of variable "mul".
5 | ))
```

***
[Previous page](https://github.com/ChosenChris/LispInterpreter/wiki/Boolean-operations)
|
[Home](https://github.com/ChosenChris/LispInterpreter/wiki)
|
[Next page](https://github.com/ChosenChris/LispInterpreter/wiki/Functions)