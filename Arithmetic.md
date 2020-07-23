### Types
Bird lang uses dynamic typing to determine the types of the numbers.\
A number can either be an integer or float.\
Some operations may convert the type to avoid losing precision during computations.

_Example:_
```coffee
> 1 / 2
0.500000
```

### Basic operations
Bird Lang provides basic arithmetic operations between numbers such as:

| Name          |  Symbol  |
| ------------- | -------- |
| Add           |     +    |
| Subtract      |     -    |
| Divide        |     /    |
| Multiply      |     *    |
| Power         |     ^    |
| Modulus       |     %    |


_Example:_
```coffee
> 1 + 2 % 3 - 4 * 5 / 6 ^ 7
2.999928
```

### Operator precedence
The natural mathematic order of operations such à multiply or divide are taken into account.\
You can change the order of operations with parentheses:

_Example:_
```coffee
> (2 + 3) * 4
20
```

### Unary Operators
Unary operators are supported for numbers

_Example:_
```coffee
> -5 + 8
3
```

_Example:_
```coffee
> --5 + 8
13
```

### Mathematical constants
Bird Lang contains the following constants:

| Name          | Value             | Explanation             |
| ------------- | ----------------- | ----------------------- |
| PI            | 3.141592653589793 | The traditionnal number |
| TAU           | 6.283185307179586 | Two times pi            |
| PHI           | 1.618033988749895 | The golden ratio        |
| EULER         | 2.718281828459045 | Euler’s number          |
| SQRT1_2       | 0.707106781186547 | Square root of 1 / 2    |
| SQRT2         | 1.414213562373095 | Square root of 2        |