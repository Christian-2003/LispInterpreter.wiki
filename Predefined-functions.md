# 1. Predefined functions:
Predefined functions are functions, which are incoded into to source code of the Lisp Interpreter. These functions can work in a completely different way, than any functions that might be implemented manually in Lisp.

<br/>

## 1.1. List of predefined functions:
[sin](https://github.com/ChosenChris/LispInterpreter/wiki/Predefined-functions#21-sin)<br/>
[cos](https://github.com/ChosenChris/LispInterpreter/wiki/Predefined-functions#22-cos)<br/>
[tan](https://github.com/ChosenChris/LispInterpreter/wiki/Predefined-functions#23-tan)<br/>
[sqrt](https://github.com/ChosenChris/LispInterpreter/wiki/Predefined-functions#24-sqrt)<br/>
[isNumber](https://github.com/ChosenChris/LispInterpreter/wiki/Predefined-functions#25-isnumber)<br/>
[length](https://github.com/ChosenChris/LispInterpreter/wiki/Predefined-functions#26-length)<br/>
[charAt](https://github.com/ChosenChris/LispInterpreter/wiki/Predefined-functions#27-charat)<br/>

<br/>
<br/>
<br/>

# 2. List of predefined functions:

<br/>

## 2.1. `sin()`:
### Usage:
This function returns the sine value of the specified position x.

This function is available since **v6.0**.

### Parameter:
_x_<br/>Represents the position of the sine value.

### Return value:
Sine value of the specified position x.

### Example:
```Lisp
1 | (defun main ()
2 |     (princln sin(5))
3 | ))
```

<br/>

## 2.2. `cos()`:
### Usage:
This function returns the cosine value of the specified position x.

This function is available since **v6.0**.

### Parameter:
_x_<br/>Represents the position of the cosine value.

### Return value:
Cosine value of the specified position x.

### Example:
```Lisp
1 | (defun main ()
2 |     (princln cos(5))
3 | ))
```

<br/>

## 2.3. `tan()`:
### Usage:
This function returns the tangency value of the specified position x.

This function is available since **v6.0**.

### Parameter:
_x_<br/>Represents the position of the tangency value.

### Return value:
Tangency value of the specified position x.

### Example:
```Lisp
1 | (defun main ()
2 |     (princln tan(5))
3 | ))
```

<br/>

## 2.4. `sqrt()`:
### Usage:
This function returns the root of a specified number.

This function is available since **v6.0**.

### Parameter:
_radical_<br/>Represents value, whose root should be found.

### Return value:
Root of the specified value.

### Example:
```Lisp
1 | (defun main ()
2 |     (princln sqrt(25))
3 | ))
```

<br/>

## 2.5. `isNumber()`:
### Usage:
This function checks wether it's passed parameter represents a number.

This function is available since **v6.0**.

### Parameter:
_number_<br/>Whatever should be checked to be a number.

### Return value:
Wether the parameter represents a number.

### Example:
```Lisp
1 | (defun main ()
2 |     (if (= isNumber(15) T) (
3 |         (princln "Condition is true.")
4 |     ))
5 | ))
```

<br/>

## 2.6. `length()`:
### Usage:
This function returns the length (in characters) of any passed argument.

This function is available since **v6.0**.

### Parameter:
_string_<br/>Whose length should be determined.

### Return value:
Length of the passed parameter.

### Example:
```Lisp
1 | (defun main ()
2 |     (princln length("Hello World"))
3 | ))
```

<br/>

## 2.7. `charAt()`:
### Usage:
This function returns the character at the specified position of the String. If an incorrect position (e.g. a String) is passed as parameter, the pirst character of the string is returned. If the passed position is below 0, the first character of the String is returned. If the passed position is greater than the [length](https://github.com/ChosenChris/LispInterpreter/wiki/Predefined-functions#26-length) of the String, it's last character is returned.

This function is available since **v7.0**.

### Parameters:
_string_<br/>String, from which the character should be retrieved.

_position_<br/>Position, at which the character should be retrieved.

### Return value:
The character at the specified position of the specified String.

### Example:
```Lisp
1 | (defun main () (
2 |     (princln charAt("Test String" 7))
3 | ;;                          ^
4 | ))
```