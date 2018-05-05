Simplify is a utility for transforming an expression into a smaller, equivalent form. In many cases, this may just evaluate the expression, for example, passing `8 + 4 * 2` to `simplify` will give the result `16`. However, simplify can also work around unknowns. For example the result of `x + 4 * 2` is `x + 8`.

# Conversions

To demonstrate a few use cases for `simplify` let's do some unit conversions.

To do this we will use variables. Variables allow a word (any combination of letters and underscores) to be associated with a value. To assign a variable in simplify use the `:` operator, with the variable on the left-hand side, and the value on the right. For example:

```
Bytes_In_A_Kilobyte : 1024
``` 

Using variables, and a simple expression lets convert 20 kilobytes to megabytes.
```
$ simplify "Kb: 1 * 1024" "Mb: Kb * 1024" "20 * Kb / Mb"
1024
1048576
0.01953125
```

The first two lines are the result of variable assignments. When an assignment is run it resolves to whatever is on the right side of the `:` operator. The final line is the result of `20 * Kb / Mb`.

Simplify can also solve for the unknown using the `isolate` flag. For example, 
```
$ simplify --isolate Mb "Kb: 1 * 1024" "20 * Kb / Mb = 0.01953125"
1024
Mb = 1048576
```

A variable is "isolated" when it is the item on one side of an `:`, `=`, `>`, or `<` operator.
The `isolate` flag does nothing if the variable is not present in the expression.