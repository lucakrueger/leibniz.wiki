# Standard Library

## main

### main

> ```
> main => number | none
> ```
>
> Main Function
>
>
> **Returns** `number | none`

## Builtin (always bundled, can't be imported)

### Print

> ```
> print -> value => value
> ```
>
>- `value` Any value
>
> Prints `value`
>
> **Returns** `value` (same valued that was supplied as parameter)

### Call

> ```
> call -> function list => value
> ```
>
> Calls a function with given arguments
>
>- `function` function with supplied arguments as parameters
>- `list` a list
>
> **Returns** `value` The returned value of the called function

### Range

> ```
> range -> min max => list
> ```
>
> Creates a list containing all whole numbers between `min` and `max`
>
>- `min` Number
>- `max` Number
>
> **Returns** `list`

### Len

> ```
> len -> list => number
> ```
>
> Get the length of a list
>
>- `list` a list
>
> **Returns** `number`

### Identical

> ```
> identical -> list => :true | :false
> ```
>
> Check if all elements in list are identical
>
>- `list` a list
>
> **Returns** `:true` or `:false`

### Splice

> ```
> splice -> list start end => list | error
> ```
>
> Splices list, removes all items < start and >= end
>
> Example: `splice -> [1, 2, 3, 4, 5] 1 4` returns `[2, 3, 4]`
>
>- `list` a list
>- `start` a number, start index
>- `end` a number, end index
>
> **Returns** `list`

### Foreach

> ```
> foreach -> list function => value | :none
> ```
>
> Goes over every item in `list` and executes `function`. The returning value will be the next result. If the end is reached, `result` will be returned
>
>- `list` a list
>- `function` a function (with the parameters `elem, index, list, result` defined). Example: `iter -> elem index list result`
> - - `elem` Current element
> - - `index` Current index
> - - `list` Whole list
> - - `result` Current result, after foreach function finished this value will be returned
>
> **Returns** `value` or `:none`

> ```
> foreachspec -> list function first => value
> ```
>
> Its essentially the same as `foreach`. It is just possible to specify the first value of result.
>
>- `list` see `foreach`
>- `function` see `foreach`
>- `first` Any value. First value of `result`
>
> **Returns** `value`

> ```
> foreachls -> list function => list
> ```
>
> Its essentially the same as `foreach`. It just stores all the returning values in a list. Returns this list in the end.
>
>- `list` see `foreach`
>- `function` see `foreach`
>
> **Returns** `list`

## Std

### If-Else

> ```
> if -> condition success => success | :none
> ```
>
>- `condition` either `:true` or `:false`
>- `success` Any value
>
> If `condition = :true` **returns** `success`
>
> If `condition = :false` **returns** `:none`

> ```
> if -> condition success fail => success | fail
> ```
>
>- `condition` either `:true` or `:false`
>- `success` Any value
>- `fail` Any value
>
> If `condition = :true` **returns** `success`
>
> If `condition = :false` **returns** `fail`

## List

### Head

> ```
> Head -> list => value | :none
> ```
>
> Gets the head of a list
>
>- `list` a list
>
> **Returns** `value` or `:none` (if list is empty)

### Tail

> ```
> Tail -> list => list | :none  
> ```
>
> Gets the tail of a list
>
>- `list` a list
>
> **Returns** `list` or `:none` (if list has less or equal than 1 elements)

### Search

> ```
> Search -> list target => number | :none
> ```
>
> Searches for a specific item in list. Returns index of this item
>
>- `list` a list
>- `target` Any value
>
> **Returns** `number`

## Maths

### Set

> ```
> Set -> ls => :true | :false
> ```
>
> Example: `(Set: [(x < 10), (x = x**2)])`
> Checks if all conditions in list/set are true
>
>- `ls` a list of `:true | :false`
>
> **Returns** `:true` or `:false`

### Sum

> ```
> Sum -> start end function => number
> ```
>
> Calculates the sum of a function. Equivalent to Sigma in mathematics
>
>- `start` starting number
>- `end` ending number
>- `function` a function (with the parameters, `elem, index, list, result`)
>
> **Returns** `number`

> ```
> Sumls -> ls => number
> ```
>
> Sum of all elements in a list
>
> `ls` a list
>
> **Returns** `number`

### Product

> ```
> Product -> start end function => number
> ```
>
> Calculates the product of a function. Equivalent to Big-Pi in mathematics
>
>- `start` starting number
>- `end` ending number
>- `function` a function (with the parameters `elem, index, list, result`)
>
> **Returns** `number`

> ```
> Productls -> ls => number
> ```
>
> Product of all the elements in list
>
>- `ls` a list
>
> **Returns** `number`

## Api

### Route

> ```
> route -> url function => value
> ```
>
> Resolve a url and execute the correct route
>
>- `url` a string in the format `/.../.../...`
>- `function` a function (with the parameters `url`, args)
>
> **Returns** `value`
