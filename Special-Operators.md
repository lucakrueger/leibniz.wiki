# Special Operators

## General Syntax

```
(a => b)
```

## Basic Assignment

It is possible to create new variables.
This is possible by using the assignment operator.

```
(a => b)
```

This will create a new variable `a` and sets it to the value `b`

## Split Assignment

If we have an array as input, we can also split it up in multiple variables.

```
([a | b | c | ...n] => list)
```

You could represent the assignments like this
`n => list[n]`

The nth variable will get the nth-value of list.

Using the example from above:
```
a => list[0]
b => list[1]
c => list[2]
...
```

A widely used example of this method is used to split array into a `head` and `tail`.
Head being the first element of a list and the tail being a collection of all the following.

```
[Head | Tail] => [5, 4, 3, 2, 1]

will result in:
Head = 5
Tail = [4, 3, 2, 1]
```

The last variable will always get assigned to all the remainding elements in the list.