# Getting Started

## Philosophy

The language is a general purpose functional programming language.
It is designed to be a light introduction into this paradigm without a steep learning curve.

## Functions

As the description already suggests, the language is functional, that means it is based on individual functions, rather than objects for example.
To get a better understanding of this concept, I strongly advise you to read more about it.

```
function -> a b => c
```

A function is always defined in the same way.
1. `name`
2. `arguments`
3. `returning value`

In contrast to other languages we don't have to write an identifier like `void`, `function`, `fun`, etc. but just the name.
Following that we list all the arguments.

**Note: We don't separate the arguments with a comma like in most other languages**


An example of a function would be:
`message -> arg => "Hello World"`

When executing this, we would get the returning value `"Hello World"`.


## Function Calls

Function calls are also a bit different to other languages.

```
(function: a, b, c)
```

In languages like Javascript (for example) we would write the same thing as

```
function(a, b, c)
```


## Datatypes

The language has a handful of datatypes. Such as:

```
strings
numbers
arrays
atoms (created by writing :name)
```

3 of the 4 Datatypes are the typical types you will find in every language.
The last one, other than string, that store a string of text, will store their own name. This can be useful for pattern matching or comparisons.

## Main function

Now that you know the basics, you can write your first function.

The default function that gets executed if you run your script is `main`.

To get started create a new main function without any parameters and run the script.