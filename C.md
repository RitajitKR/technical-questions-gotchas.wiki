## Language Concept

* The result of a comparison operator is either 0 or 1 based on the comparison result. Since there is no Boolean in C. (**^1**)

## Memory Address Management

## Input and Output

* ```printf("%d", scanf(<<anything>>)```  : prints no. of inputs scanned.
* ```gets()``` can read a string with spaces but a normal ```scanf()``` with %s can not.
* ```%d.*s``` means The precision is not specified in the format string, but as an additional integer value argument preceding the argument that has to be formatted.
* The ```printf()``` function returns the number of characters successfully printed on the screen.
* The return type of ```getchar()``` is ```int``` to accommodate EOF which indicates failure.

## Loops

* In loop conditions, if condition is not boolean, an integer is always considered as true. Eg: ```int i=0; for(;i;++i){}``` run infinitely. (Ref. **^1**)

## Functions

* If a function name is used without parentheses, the reference to the function name simply generates a pointer to the function, which is then discarded.

## File Handling

* ```fputs()``` and ```fwrite()``` can accept FILE stream stdout and can output the given string but the input string wouldn’t result in formatted (i.e. containing format specifiers) output. ```fprintf()``` can be used for formatted output. That’s why ```fprintf(stdout,"=%d=",a);``` and ```printf("=%d=",a);``` both are equivalent.
