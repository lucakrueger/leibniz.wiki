# Operators

## General Syntax

```
(a = b)
(a + b)
...
```

### Chained

Operators can also be chained.

```
(a + b + c + d)
(a + b = d)
...
```

**Important** Operators are **always** evaluated from left to right.

`(a + b * c)` is **not** the same as `(a + (b * c))`

> ```
>(a + b * c) will be evaluated as ((a + b) * c)
>```

>**Other Example:**
>```
>(a * b / c + d - e) will be evaluated as ((((a * b) / c) + d) - e)
>```

## Arithmetic Operators

**Returns** `number`

`+` Addition

`-` Subtraction

`*` Multiplication

`/` Division

`**` Exponentiation
>`(base ** exponent)`

`root` Root
>`(radicant root degree)`

`%` Remainder

## Relational Operatos

**Returns** `:true | :false`

`=` Equality

`/=` Inequality

`<` Less than

`<` Less than or equal

`>` Greater than

`>=` Greater than or equal

`≈` Approximately equal (Checks equality with a tolerance of 0.01)
>`1.304 ≈ 1.301` returns :true

## List Operators

**Returns** `list`

`++` Joins two lists
> if right value is not a list, it gets appended to left list
>
> `[2, 3, 4] ++ 8` returns `[2, 3, 4, 8]`

> if let value is not a list, it will become the new first value in right list. All elements will be shifted by one
>
> `8 ++ [2, 3, 4]` returns `[8, 2, 3, 4]`

> if both values are not lists, a new list containing them will be created
>
> `8 ++ 2` return `[8, 2]`

`--` Removes elements from list
> if both values are lists, all elements the right one contains will be removed from left list
>
> `[1, 2, 3, 4, 5] -- [3, 4]` returns `[1, 2, 5]`

> if only left value is a list, every element from it that is equals to right value will be removed
>
> `[1, 2, 3, 3, 3, 4, 5] -- 3` returns `[1, 2, 4, 5]`

> In all the other cases, left value will be returned
>
> `5 -- [5, 8, 9, 10]` returns `5`

## Element Operators

**Returns** `:true | :false | list`

`e` Element of
> Checks if left is element of right list
>
> `3 e [1, 2, 3, 4, 5]` returns `:true`
>
> `8 e [1, 2, 3, 4, 5]` returns `:false`
>
> `[1, 2] e [1, 2, 3, 4]` returns `:false`, left value cannot be an array

`\` Elements except
> Removes all elements of right list from left list
>
> See `--`

## Other Operators

`±` Plus-Minus

**Returns** `list`

> `(a ± b)` returns `[(a+b), (a-b)]`