Bird Lang includes logical operators such as:
- and
- or
- not

All the operators can be used with numbers or variables:

### And & Or

_Example with numbers:_
```cpp
> 1 and 2 or 2 and 3
false
```

_Example with variables:_
```cpp
> var a = 2
2
> var b = 3
3
> a or b and b or a
true
```


You can reverse a value using the `not` operator:

_Example with numbers:_
```cpp
> not 1
0
> not 0
1
```
### Not
You can reverse a value using the `not` operator.

_Example with variables:_
```cpp
> var a = 2
2
> var b = 2
2
> not a - b
1
```
