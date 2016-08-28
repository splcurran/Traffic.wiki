# Cars

Cars are defined by street exits. Any digit character adjacent to a street exit is a car with an initial direction away from the exit, and initial value equal to the digit.

The following code makes a car with value 3 moving right:
```
####
@3
####
```
Cars are signed longs, and can hold values between -2<sup>63</sup> and 2<sup>63</sup>.

## Movement

Cars follow specific patterns of movement. A car will always continue moving in a straight line, until it becomes obstructed. Once the cars path forward is blocked, it will first attempt to turn right. If it can't turn right, it will turn left. If it can't turn left, it will turn around. The only exception is that a car will not turn around if one of the objects blocking its path is a red light. It will wait for a red light rather than turning around.