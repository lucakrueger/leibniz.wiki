# Sets

Sets are a way to filter a list.
A set always returns a list.

### General Syntax

```
{ x y z ... | x <- list, y => a, z => b, ..., (x = h), (y = i), (z = j), ... | x }
```

```
{ Variables | iterator, assignments, conditions | result }
```

### Basic Set

Suppose we have a list named `list` containing integers from 1 to 10.
Now we want to get all numbers that are smaller than 5.

```
{ x | x <- list, (x < 5)}
```

First we create a variable named `x`.

Next we set `x` as the iterator. That just specifies that we want to iterate over `list` and that `x` will contain every element.

After that we specify a condition. In this case we want to check if `x`, the current element, is smaller than 5. If this condition is true, the current element will be appended to the resulting list.

If we run this code, the result will be `[1, 2, 3, 4]`.

### Sets with multiple variables

Again, suppose we have a list containing integers from 1 to 10.
Now instead of having a fixed number (like 5, in the example before), we want to choose it.
That means we have to wrap it in a function like this.

```
lessthan -> max => {x y | x <- list, y => max, (x < max)}
```

Like before we create `x`.
Following we create a second variable `y`.

As already demonstrated we specify the iterator.
After that, in contrast to the example before, we have to initialize `y`. This is done using the `=>` operator.
The right side can be either a variable name or an expression

**Important** If you want to use 'external' variables, variables that are not created inside the set, you have to 'wrap' them first.
You can't use these variables inside an expression.

Example:
```
y => (function: max). This will not work, max is not wrapped, that means its not available inside the set
```
```
y => max. This works, max is now wrapped in y. (To make it clearer you could also use a variable in the set called max)
```

**Remember:** To use external variables inside a set, wrap them first

As before, we then create a condition, in this case it is `x < y` or because `y` is wrapped it actually means `x < max`

Now we can change `max` on the fly by just calling the function.

### Sets with return values

When all conditions are met, we normally would add the current element to the resulting list, but in some cases this is not very helpful.
Thats why it's also possible to return a custom return value.

To demonstrate this, we will create a little function to search a list for a specific element, and return the index

```
Search -> list target => ...
```

The set is pretty similar to the ones we created before.

```
{iter tar | iter <- list, tar => target, (iter = tar) | index}
```

This is pretty self explanatory, if you know the basics of sets.
The only difference is the end of the set.

```
| index
```

It just means that we want to add the current index to the resulting array if all conditions are met, in this case if the current element equals to the target.

But `index` is not defined? How is it possible to use it?
There are some variables that are automatically initialised in a set. These are:
```
elem - the current element, the same as the iterator
index - the current index (number)
list - the whole input list
result - the list containing all the results so far
```