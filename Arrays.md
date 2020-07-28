Bird Lang supports dynamic typed arrays to store any of this types:
- Integers
- Floats
- Strings
- Functions
- Arrays

### Array declaration
To declare an array, you can use the brackets `[]` characters:

_Example:_
```coffee
> var array = [1, 1.618, "hello", fn(a, b) -> a + b, [1, 2, 3, 4, 5]] 
[
    1,
    1.618000,
    "hello",
    <function >,
    [
        1,
        2,
        3,
        4,
        5
    ]
]
```