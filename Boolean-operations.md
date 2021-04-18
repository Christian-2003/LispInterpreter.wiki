# 1. Boolean comparisons:
A boolean comparison compares two (ALWAYS TWO) values and returns a boolean as a result.

<br/>
<br/>
<br/>

# 2. Booleans:
There are two boolean values, that can be used with my interpreter:

### The value "T"
The value `T` represents the boolean _true_.

### The value "NIL"
The value `NIL` represents the boolean _false_.

If a condition is true, the value _T_ will be returned. On the other hand, if a condition is false, the value _NIL_ will be returned.

### An example:
```lisp
1 | (defun main () (
2 |     (var A)                             ;Declare the variable A.
3 |     (Setf A 15)                         ;Set the value of A to 15.
4 |
5 |     (if (= A 15) (                      ;Condition checks wheter A is equal to 15.
6 |         (princ "A is equal to 15.")     ;Text will be printed if A is equal to 15.
7 |     ))
8 |
9 |     (if (! A 15) (                      ;Condition checks wheter A is not equal to 15.
10|         (princ "A is not equal to 15.") ;Text will be printed if A is not equal to 15.
11|     ))
12| ))
```
### Output:
```
A is equal to 15.
```
### What happened?
In line 1 we declared a new variable with the name A. As you know from the chapter _3 Keywords_, the value of a declared variable is 0.00 at first. However, that is changed in line 2, where we set the value of A to 15.

In line 4, there is an if-statement (see chapter _3 Keywords_). The condition of the statement checks through the operator `=` (more on that later), if the two next values, which are the value of A and 15 are _identical_. Since the value of A is 15, the condition returns the boolean _T_. 
Therefore, the expression inside the if-statement (line 5) is executed.

In line 8, there is another if-statement. The condition of this statement checks through the operator `!`, if the two next values, which are the value of A and 15 are _not identical_. Since the value of A is 15, the condition returns the boolean _NIL_.
Therefore, the expression inside the if-statement (line 9) is not executed.

<br/>
<br/>
<br/>

# 3. Boolean operators:
There are currently a total of four operators which can be used with my interpreter.

<br/>

## 3.1. The operator "=":
The operator `=` compares the two next values. If they are **identical**, the boolean _T_ will be returned. If they are not identical, the boolean _NIL_ will be returned.

The operator _=_ can compare multiply types of values:
- numbers
- strings
- booleans

### An example might be:
```lisp
1 | (if (= 3 3) (                        ;Checks wheter 3 is equal to 3 (This is the case, therefore "T" is returned).
2 |     (princ "The condition is true.") ;statement is executed if the condition returns "T".
3 | ))
```
### Output:
```
The condition is true.
```
### What happened?:

The condition in the if-statement checks the condition `(= 3 3)`. This translates to _3 = 3_, which is true. Therefore the boolean _T_ is returned.

<br/>

## 3.2. The operator "!":
The operator `!` compares the next two values. If these are **not identical**, the value _T_ will be returned. If they are identical, the value _NIL_ will be returned.

The operator _!_ can compare multiple types of values:
- numbers
- strings
- booleans

### An example might be:
```lisp
1 | (if (! 5 3) (                        ;Checks wheter 5 is not equal to 3 (This is the case, therefore "T" is returned).
2 |     (princ "The condition is true.") ;statement is executed if the condition returns "T".
3 | ))
```
### Output:
```
The condition is true.
```

### What happened?:

The if-statement in line 1 checks the condition `(! 5 3)`, which translates to _5 != 3_. This condition is true (since 5 is not equal to 3), therefore the boolean _T_ is returned.

<br/>

## 3.3. The operator "<":
The operator `<` compares the next two values. If the first of the two values is **less than** the second value, the boolean _T_ is returned. If the first value is equal to or larger than the second value, the boolean _NIL_ is returned.

The operator _<_ can only compare numerical values, such as numbers.

### An example might be:
```lisp
1 | (if (< 3 7) (                        ;Checks wheter 3 is less than 7 (This is the case, therefore "T" is returned).
2 |     (princ "The condition is true.") ;statement is executed if the condition returns "T".
3 | ))
```
### Output:
```
The condition is true.
```

### What happened?:
The if-statement in line 1 checks the condition `(< 3 7)`, which translates to _3 < 7_. This condition is true, therefore the boolean _T_ is returned.

<br/>

## 3.4. The operator ">":
The operator `>` compares the next two values. If the first of the two values is **more than** the second value, the boolean _T_ is returned. If the first value is equal to or less than the second value, the boolean _NIL_ is returned.

The operator _>_ can only compare numerical values, such as numbers.

### An example might be:
```lisp
1 | (if (> 5 3) (                        ;Checks wheter 5 is more than 3 (This is the case, therefore "T" is returned).
2 |     (princ "The condition is true.") ;statement is executed if the condition returns "T".
3 | ))
```
### Output:
```
The condition is true.
```

### What happened?:
The if-statement in line 1 checks the condition `(> 5 3)`, which translates to _5 > 3_. This condition is true, therefore the boolean _T_ is returned.

<br/>

## 3.5. The operator ">=":
The operator `>=` compares the next two values. If the first of the two values is **more than** or **equal to** the second value, the boolean _T_ is returned. If the first value is less than the second value, the boolean _NIL_ is returned.

The operator _>=_ can only compare numerical values, such as numbers.

### An example might be:
```lisp
1 | (if (>= 5 3) (                       ;Checks wheter 5 is more than or equal to 3 (This is the case, therefore "T" is returned).
2 |     (princ "The condition is true.") ;statement is executed if the condition returns "T".
3 | ))
```
### Output:
```
The condition is true.
```

### What happened?:
The if-statement in line 1 checks the condition `(>= 5 3)`, which translates to _5 >= 3_. This condition is true, therefore the boolean _T_ is returned.

<br/>

## 3.6. The operator "<=":
The operator `<=` compares the next two values. If the first of the two values is **less than** or **equal to** the second value, the boolean _T_ is returned. If the first value is less than the second value, the boolean _NIL_ is returned.

The operator _<=_ can only compare numerical values, such as numbers.

### An example might be:
```lisp
1 | (if (<= 1 3) (                       ;Checks wheter 1 is less than or equal to 3 (This is the case, therefore "T" is returned).
2 |     (princ "The condition is true.") ;statement is executed if the condition returns "T".
3 | ))
```
### Output:
```
The condition is true.
```

### What happened?:
The if-statement in line 1 checks the condition `(<= 1 3)`, which translates to _1 <= 3_. This condition is true, therefore the boolean _T_ is returned.

***
[Previous page](https://github.com/ChosenChris/LispInterpreter/wiki/Arithmetic-operations)
|
[Home](https://github.com/ChosenChris/LispInterpreter/wiki)
|
[Next page](https://github.com/ChosenChris/LispInterpreter/wiki/List-of-available-keywords)