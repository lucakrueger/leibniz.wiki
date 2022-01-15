# Operators

## Syntax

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

`+` Addition

`-` Subtraction

`*` Multiplication

`/` Division

`**` Power
>`(base ** exponent)`

`root` Root
>`(radicant root degree)`