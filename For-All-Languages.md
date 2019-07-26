## 🔨 Operators and Operations
- ``` int a=5, b=10; a=(a+b) – (b=a); ``` : Swaps a and b in one line.

## ➿ Logic and Flow
- ### Fall Through in switch case
Use e ```break``` after every ```case``` in a `switch case` to avoid execution continuing beyond the matched case, ie, *fall through*.

- ### Extra Semicolons

Semicolons after `for` and `while` statements will cause them to be interpreted as "empty loops".

```C
int i;
for (i = 0; i < 5; i++);{
  printf("I'm printed once\n");
}
while (i < 10); // program goes into infinite loop
  i++;          // this code is never executed
```

Adding semicolons adjacent to each other in code blocks is perfectly legal and is ignored by the compiler. You can also omit components of a `for` statement by putting nothing between semicolons or between semicolons and parentheses.
```C
int i = 0;
for (; i++ < 5;) { // i=1,2,3,4,5
    printf("%d\n", i);;;;;;;;;;;;;
}
```