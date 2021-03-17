# Boolean comparisons
A boolean comparison compares two (ALWAYS TWO) values and returns a boolean as a result.
***

## Booleans
There are two boolean values, that can be used with my interpreter:

### The value "T"
The value `T` represents the boolean _true_.

### The value "NIL"
The value `NIL` represents the boolean _false_.

If a condition is true, the value _T_ will be returned. On the other hand, if a condition is false, the value _NIL_ will be returned.

### An example
```lisp
1 | (var A)                             ;Declare the variable A.
2 | (setf A 15)                         ;Set the value of A to 15.
3 |
4 | (if (= A 15) (                      ;Condition checks wheter A is equal to 15.
5 |     (princ "A is equal to 15.")     ;Text will be printed if A is equal to 15.
6 | ))
7 |
8 | (if (! A 15) (                      ;Condition checks wheter A is not equal to 15.
9 |     (princ "A is not equal to 15.") ;Text will be printed if A is not equal to 15.
10| ))
```
### Output
```
A is equal to 15.
```
### What happened?
In line 1 we declared a new variable with the name A. As you know from the chapter _3 Keywords_, the value of a declared variable is 0.00 at first. However, that is changed in line 2, where we set the value of A to 15.

In line 4, there is an if-statement (see chapter _3 Keywords_). The condition of the statement checks through the operator `=` (more on that later), if the two next values, which are the value of A and 15 are _identical_. Since the value of A is 15, the condition returns the boolean _T_. 
Therefore, the expression inside the if-statement (line 5) is executed.

In line 8, there is another if-statement. The condition of this statement checks through the operator `!`, if the two next values, which are the value of A and 15 are _not identical_. Since the value of A is 15, the condition returns the boolean _NIL_.
Therefore, the expression inside the if-statement (line 9) is not executed.
***

## Operators
There are currently a total of four operators which can be used with my interpreter.
### The operator "="
The operator `=` compares the two next values. If they are _identical_, the boolean _T_ will be returned. If they are not identical, the boolean _NIL_ will be returned.