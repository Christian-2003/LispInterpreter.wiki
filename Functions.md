# 1. General information:
In Lisp, every bit of source code is written into functions. The first function which is executed by my interpreter is the **main**-function. From there on you can execute any other function, or source code inside said function.

<br/>
<br/>
<br/>

# 2. Syntax:
As always, everything in Lisp is written into lists. The main function consists of a list which includes four seperate elements:

<br/>

## 2.1. Elements of a function definition:

### A keyword:
This keyword indicates that a new function is declared. This keyword is named `defun`. For further information see the [list of available keywords](https://github.com/ChosenChris/LispInterpreter/wiki/List-of-available-keywords#17-the-keyword-defun).

### The function's name:
The next element represents the name of the function. This name can be (almost) everything. Remember, that a name must always start with a letter.

### A list of parameters:
The next element is a list of parameters. Everytime the function is called, an equal number of parameters have to be passed onto the function. Since parameters are handled just like any other variable in my Lisp dialect, you need to remember that such parameters can take on any type, such as a String, when you intend it to be e.g. a number. Be careful when you pass parameters onto a function!

### A list of statements:
The last element in this list represents all statements inside the function. Whenever the function gets called, all these statements are executed until a _return_-statement is found. For further information see the [list of available keywords](https://github.com/ChosenChris/LispInterpreter/wiki/List-of-available-keywords).

<br/>

## 2.2. An example
```lisp
1 | (defun print_sum (a b) (
2 |     (princ "sum = ")
3 |     (princln (+ a b))
4 | ))
```
As you can see: This function prints the sum of the two values which are passed as parameters.

In line 1, you can see the keyword **defun** which indicates that a new function is defined. Next to the keyword, there is the function name _print_sum_. Whenever this function should be called, you must use this name. After the function name, there is a list of parameters. In this case, there are just the parameters _a_ and _b_. Whenever this function is called, exactly two values must be passed onto the function. After that, in lines 2 and 3, you can see the two statements which are executed when the function is called.

<br/>
<br/>
<br/>

# 3. Return values:
Whenever the interpreter encounters the _return_-statement, the function returns the value right next to the keyword. For further information on the _return_-statement, you can view the [list of available keywords](https://github.com/ChosenChris/LispInterpreter/wiki/List-of-available-keywords#18-the-keyword-return).

The second element in this list represents the value to be returned. There are multiple values, which can be returned:
- Any numeric value
- Any String
- Any Boolean
- The return value of another function
- The value of a variable
- The result of a arithmetic operation

If you do not specify the return value, the value _0.00_ is simply returned.

### An example for return values might be:
```lisp
1 | (defun sum (a b) (
2 |     (return (+ a b)) ;Return the result of a + b.
3 | ))
```

<br/>
<br/>
<br/>

# 4. Function call:
Functions can be called from any other function. For that, you just have to name the function. Right after the function name, you add a parenthesis in which you give all the values which should be passed as parameters. Lets take the example function "print_sum" from above and call the function from inside the "main"-function:
```lisp
1 | (defun main () (
2 |     (princln "before function call.")
3 |     (print_sum(5 8)) ;Calls the function "print_sum" with the parameters 5 and 8.
4 |     (princln "after function call.")
5 | ))
```
### Output:
```
before function call.
sum = 13
after function call.
```
The statement in line 2 is executed. Right after that, the function _print_sum()_ is executed in line 3. Every statement inside this function is then executed. After that, the interpreter continues to execute the statements inside the _main()_-function in line 4.

If we take the slightly modified version of _print_sum()_ named _sum()_, which returns the sum of the two parameters, an example might look like this:
```lisp
1 | (defun main () (
2 |     (princ "The sum of 2 and 9 is equal to ")
3 |     (princln sum(2 9)) ;Print the return value of the function "sum()".
4 | ))
```
### Output:
```
The sum of 2 and 9 is equal to 11
```
The statement in line 2 is executed. Right after that in line 3, the return value of the function _sum()_ is printed.

Return values can be incorporated in multiple occurrences:
- Changing a variable's value
- Printing a value
- Another return value
- Any arithmetic operation

<br/>
<br/>
<br/>

# 5. The main()-function:
The main function is the first function to be executed by the interpreter. Unlike other functions, which might have parameters, the _main()_-function must not have any parameters. The _main()_-function does not have a return value as well. You can still end the functions iteration through a _return_-statement. However, any returned value is simply ignored.

### An exemplary main()-function:
```lisp
1 | (defun main () (
2 |     (princ "This is the main()-function.")
3 | ))
```

<br/>
<br/>
<br/>

# 6. Recursion:
> As everybody anticipated: Yes, my Interpreter supports recursion.

I will not go into any further details about recursion, since it works like is does in most other programming languages as well.

You can call a function from inside a function. As long as you have an intact recursion anchor, there are no problems with that.

### A simple recursive algorithm might look like this:
```lisp
1  | (defun main () (
2  |     (var n)
3  |     (setf n 0)
4  |     (while (< n 10) (
5  |         (princ "fib(")
6  |         (princ n)
7  |         (princ ")=")
8  |         (princln fib(n))
9  |         (setf n (+ n 1))
10 |     ))
11 | ))
12 | 
13 | (defun fib (n) (
14 |     (if (< n 2) ( ;Recursion anchor
15 |         (if (= n 0) (
16 |             (return 0)
17 |         ))
18 |         (if (= n 1) (
19 |             (return 1)
20 |         ))
21 |     ))
22 |     (if (> n 1) (
23 |         (return (+ fib((- n 1)) fib((- n 2))))
24 |     ))
25 | ))
```
### Output:
```
fib(0)=0
fib(1)=1
fib(2)=1
fib(3)=2
fib(4)=3
fib(5)=5
fib(6)=8
fib(7)=13
fib(8)=21
fib(9)=34
```

<br/>
<br/>
<br/>

# 7. Predefined functions:
There are a number of predefined functions, which can be used by the developer. For further information on these function, please see their [documentation](https://github.com/ChosenChris/LispInterpreter/wiki/Predefined-functions).

<br/>

***
[Previous page](https://github.com/ChosenChris/LispInterpreter/wiki/List-of-available-keywords)
|
[Home](https://github.com/ChosenChris/LispInterpreter/wiki)