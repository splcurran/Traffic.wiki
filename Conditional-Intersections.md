It is possible to have the car's value determine which direction it should move. This is done at conditional intersections.

## Syntax

A conditional intersection needs 4 parts:

1. An operator
2. An operand (a literal or another car)
3. A `?`
4. A `!`

If it doesn't have all of these, it will not be treated as a conditional intersection.

Example:

```
##?##
  2= 
##!##
```
This is a conditional intersection that checks if the car's value equals 2 (assuming the car is coming from the right).

## How it works

When the car is in the centre of the intersection, it performs the operation with its own value and the other value. The result of the operation is only used to determine which path to take, it does not change the car's own value. If another car is present on the intersection, that car's value will be used for the calculation, instead of the literal. If the result of the operation is nonzero, it takes the path toward the `?`. If it is zero, it takes the path toward the `!`.