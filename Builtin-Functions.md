# Rounding Operations

## roundeven(x)

Round x to an even number

## round(x)

Round `x` to the nearest whole number

## ceil(x)

Round `x` up.

## floor(x)

Round `x` down.

## trunc(x)

Truncate everything after the decimal point in `x`.

# Branching Operations

## random()

Get a random number between `0` and `1`

## min(x, y)

Results in whichever parameter is closer to `-Inf`.

## max(x, y)

Results in whichever parameter is closer to `Inf`.

# Logarithms

## log(b, x)
The log function solves for `y` in the expression `b^y = x`. It differs from the traditional log function (log<sub>b</sub>x) because it does not have a subscript, instead it takes `b` as the first parameter. The `b` parameter may not be omitted, log<sub>&nbsp;</sub>x ≠ log(x) in simplify.

## ln(x)

Perform a natural log on `x`. This function is shorthand for `log(e, x)`.

# Trigonometric

## sin(x)

The length of the opposite side over the length of the hypotenuse of a right triangle.

## cos(x)

The length of the adjacent side over the length of the hypotenuse of a right triangle.

## tan(x)

The length of the adjacent side over the length of the opposite side of a right triangle.

## asin(x)

Shorthand for `1/sin(x)`

## acos(x)

Shorthand for `1/cos(x)`

## atan(x)

Shorthand for `1/tan(x)`

## scs(x)

The length of the hypotenuse over the length of the opposite side of a right triangle.

## sec(x)

The length of the hypotenuse over the length of the adjacent side of a right triangle.

## cot(x)

The length of the adjacent side over the length of the opposite side of a right triangle.

# Hyperbolic Functions

For each trigonometric function, there is a hyperbolic function, they are named the same as their trigonometric counterpart, with a _h_ appended to the end. Every hyperbolic function can be defined as `XXXh(x) = (-i)XXX(i(x))`.
Where _XXX_ is a trigonometric function.