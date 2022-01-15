# Functions

Functions are the most important parts of the program.
In contrast to other programming language, any function can have an unlimited number of implementation, meaning two functions can have the same name. They are just not allowed to have the same parameter rules (see `parameter rules`).

## General Syntax

```
Name -> a b c ... | x => Expression => Expression => ...
```

## Zero Parameters

A function that has 0 parameters can be defined like that:

```
Name => Expression
```

or

```
Name | x => Expression => ...
```

To call such a function, simply write:

```
(Name)
```

## N-Paramaters

A function that has 1 or more parameters can be defined like that:

```
Name -> a b c ... => Expression
```

or

```
Name -> a b c ... | x => Expression => ...
```

To call it, simply write:

```
(Name: a, b, c, ...)
```

## Chained functions

Sometimes you need to chain some behaviour, in order for a function to work properly, that why there is a special syntax just to do that.

By putting `| x` after the arguments (where x is an arbitrary variable name) you can initialise a chained function.

You can chain as many Expression as you want by writing "=> Expression" at the end of each Expression.

The variable `x` will be assigned to each return value of the expression.

`x => expression-1 then x => expression-2 then .... then x => expression-n`

That way, all the return values can be stored and used in the following step.

## Parameter Rules

Each parameter in a function definition can have a rule.
Rules are specific limitations this parameter has to follow.
If you call a function, but not all parameter rules are satisfied, there will be an error (see `pattern matching`).

Rules are written like this:

```
x (operator value)

a (= 10)
b (< 2)
c (head: :err)
```

There are multiple rules:

```
= Equal
/= Unequal
< Less than
> Greater than
<= Less than or equal to
>= Greater than or equal to
head head of list equal to
tail tail of list equal to
```

## Pattern Matching

A key concept of this language is pattern matching.
As already mentioned, you can specify certain rules for parameters and it is possible to have multiple definitions for a single function.
The interpreter automatically chooses the function, where all parameter rules are satisfied.
It is encouraged to specify a 'neutral' function without any rules first, on top of specific implementations, to handle unexpected behaviour.

An example of pattern matching:

```
get -> a (= 1) => :first
get -> a (= 2) => :second
get -> a (= 3) => :third
``` 

Now if you call `get`, you would get a different output based on the given input.
