While moving around the map, cars can perform operations on themselves. In order to do so, it needs to step on an operator, and then step on either a number literal or another car (number literals can be span multiple spaces in the code).

If a car steps on an operator but then doesn't step on a number or another car, it will forget the operator. In other words, the operand must be directly adjacent to the operator.

## Operators

There are 12 valid operators in Traffic:

`+`: Addition

`-`: Subtraction

`*`: Multiplication

`/`: Division

`%`: Modulus

`^`: Exponentiation

`|`: N-th root

`:`: Logarithm

`=`: Equals

`~`: Not equals

`>`: Greater than

`<`: Less than

There are no decimals in Traffic, so the results of all operations are rounded down to the nearest integer.

## Performing Operations

When a car reaches the end of a number literal or hits another car, it will perform its operation (if it has seen an operator). It will always calculate this as `<itself>` `<operation>` `<other value>`. The car will then take on the value of this operation as its new value.

A car will always use another car's value over a number literal, and will execute the operation immediately (without finding the rest of the literal) if it is at a conditional intersetcion. (see [Conditional Intersections](https://github.com/splcurran/Traffic/wiki/Conditional-Intersections))