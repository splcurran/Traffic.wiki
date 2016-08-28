# Street Exits

An area with streets is hardly ever closed off. There are streets which lead out of the area. These are where street exits come in.

A street exit is put at the end of a street, like so
```
#####
    @
#####
```

The `@` is a street exit.

Street exits serve a few purposes. 

## Output

Street exits are the only way to do output in Traffic. To output with a street exit, you need to place an output character 1 space away from the exit character.

```
#####
    @ 1
#####
```

In this example, the number `1` will be output when a car reaches this exit. The output character _must_ be 1 space away, or it will not be recognized as the output. Currently, there are only a few valid characters for output: `0`-`9` outputs the corresponding digit, `N` outputs the numeric value of the car, and `C` outputs the ASCII character specified by the car's value. If any other character is used, nothing is output.

## Define Cars

Street exits are also used to define cars. Any digit character adjacent to a street exit is a car with an initial direction away from the exit, and initial value equal to the digit.

The following code makes a car with value 3 moving right:
```
####
@3
####
```

## Types of Street Exits

There are three types of street exits, `@`, `$`, and `&`. 

If a car touches `@`, the value is output and the program ends. 

If a car touches `$`, the value is output and the car is destroyed. 

If a car touches `&`, the value is output, and the car turns around and stays alive.

## Rules

There are two strict rules to follow when defining street exits:

 1. A street exit must have edges on either side of it.

  Valid: `#@#`

  Invalid: ` @ `, `#@ `, `#  @#`

 2. The path extending away from the street exit must be clear (other than the output character). That is, if you extend the path outward from where the car came from toward the edge of the map, there should be no characters except spaces.

  Valid:
  ```
  #
  @ 3
  #
  ```

  Invalid:
  ```
  #
  @ 3  #
  #
  ```