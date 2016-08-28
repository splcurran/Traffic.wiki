Traffic lights are of course an important feature of streets. Traffic lights are very important to controlling program flow, and determining how cars should move.

## Syntax

Lights have very basic syntax: `G` is a green light, `R` is a red light.

## Program Flow

Cars cannot pass through red lights. They can only pass through green lights.

Whenever a car steps onto a green light, _all_ lights toggle. This can be used to control when and where cars will move, thus allowing control over when certain actions should be taken.

## Example

```
 ########
 @2  R  $ N
#########
@3    G $ N
#########
```
In this example, the output will be `32`. In the first 2 steps of the program, both cars will advance right 2 steps. However, the `2` car will be unable to continue because it is blocked by the red light (`R`). When the `3` car reaches the green light (`G`), it will move over it, toggling all lights. At this point the light in the top street is green, so the `2` car can pass over it. The `3` will reach its exit first, followed by the `2`, resulting in an output of `32`.