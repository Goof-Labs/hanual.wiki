# The hanual alnguage
Welcome to the language documentation! Here you can find all documentation related to the languages syntax.

## Datatypes

Hanual has several datatypes, builtin ways infomation can be stored:
 - intagers
 - floats
 - strings

Intagers are whole numbers so (1,2,3,4,5,...), this also includes negative numbers.
Floats are any decimal number, these can be whole numbers as well.
Strings are a sequence of characters, or text.

## Variables

Variables are initialized with the `let` keyword followed by the variable name. The variable can be type annotated and or have an initial value. The examples below show examples.
```ts
let some_var
let some_var: int
let some_var = 10
let some_var: int = 10
```

Note that a variable, once initialized can't be initialized again untill it goes out of scope.

## Iteration

Hanual has several types of loops:

| name  | brief                                          |
|-------|------------------------------------------------|
| for   | itterates using the init, while, update format |
| while | itterates while a condition is false           |
| iter  | itterates over a list/array of items           |
| loop  | runs the same code forever                     |

### for loops

A for loop in hanual follows the same format as a forloop in C. The loop follows the format of `for`, `(`, init, while, update, `)`. The init code is run once at the start, the for loop will keep running while the `while` part is false, then the update is run followed by the codeblock afterwards. Any of these fields or all of them can be left blank although is is discoraged. The `while` part can be an implicit condition and the update can also be an implicit condition. Note that these will be applied to the variable, if there is one, in the `init`. If the condition is ambigious the compiler will either error or provide a warning. Examples:

```ts
// generic loop
for (let i=0, i < 10, i++) {}

// has implicit condition and updater
for (let i=0, <10, ++1) {}

// has blank fields
for (let i=0, , i++) {}
```

Note that the statements are separated by commas not semi colons.

### while loops

A while loop is defined by a `while` followed by a condition. The loop will keep repeating untill the condition is false. Examples:

```ts
while (a<100) {}
```

Note unlike for loops while loops can't have a blank field, and using a `while(true)` is discoraged, instead use the forever loop.

### iter loops

An iter loop is identical as a `foreach` in other languages. The loop follows the syntax: `iter`, itterable, `as`, alias. The loop will run however manny times as there are elements in the list/array. Examples:

```ts
iter (names as name) {}
```

Note that you can change the number of elements in the list at runtime and while in the loop, this is strongley discoraged as it may lead to ugly or hard to read code. This is also somewhat undefined behaviour.

### loop loop (aka forever loop)



## Data structures
## Functions