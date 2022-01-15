# Functions

Functions are the most important parts of the program.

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