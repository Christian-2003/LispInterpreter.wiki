# Code examples
To understand the lisp dialect, which can be interpreted by my interpreter, there are a few examples of lisp source code.
***
## "Hello World"-Program
```lisp
1 | (princ "Hello World")
```
### Output:
```
Hello World
```
### What happens?
The program prints the String "Hello World" in line 1.
***

## "Hello World" through a variable
```lisp
1 | (var A)
2 | (setf A "Hello World")
3 | (princ A)
```
### Output:
```
Hello World
```
### What happens?
The program declares a new variable in line 1. The value of this variable is changed to "Hello World" in line 2. The variable's value is then - as seen in line 3 - printed.
***

## Simple calculation
```lisp
1 | (var A)
2 | (setf A (+ 12 8))
3 | (princ A)
```
### Output:
```
20
```
### What happens?
The program declares a new variable in line 1. The value of this variable is changed to the result of the calculation _12 + 8_ in line 2. The variable's value is then - as seen in line 3 - printed.
***

## Use of an if-statement
```lisp
1 | (var A)
2 | (setf A 42)
3 | (if (= A 42) (
4 |     (princ "The value of A equals 42.")
5 | ))
```
### Output:
```
The value of A equals 42.
```
### What happens?
The program declares a new variable with the name A in line 1. The value of said variable is then changed to 42, as seen in line 2. The if-statement in line 3 checks wheter the value of A is equal to 42, which is true. Therefore the String in line 4 is printed.
***

## Use of an while-loop
```lisp
1 | (var A)
2 | (setf A 0)
3 | (while (< A 5) (
4 |     (princ "Iteration = ")
5 |     (princln A)
6 |     (setf A (+ A 1))
7 | ))
```
### Output:
```
Iteration = 0
Iteration = 1
Iteration = 2
Iteration = 3
Iteration = 4
```
### What happens?
The program declares a new variable with the name A in line 1. The value of said variable is then changed to 0, as seen in line 2. The while-loop in line 3 then checks wheter the value of A is less than 5. For as long as this is the case, the expressions in the lines 4 - 6 are executed.
***

## Use of the scan-keyword
```lisp
1 | (var A)
2 | (scan A)
3 | (princ A)
```
### Output:
```
>Depends on the user's input<
```
### What happens?
The program declares a new variable with the name A in line 1. In line two, the user has to input anything. After the user presses the _ENTER-button_, whatever he or she has typed is now stored in variable A. In line 3, the value of A (the user's input) is printed.
***