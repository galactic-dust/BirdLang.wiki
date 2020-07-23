Bird Lang includes logical operators such as:
- and
- or
- not

All the operators can be used with numbers or variables:

### And & Or

_Example with numbers:_
```coffee
> 1 and 2 or 2 and 3
false
```

_Example with variables:_
```coffee
> var a = 2
2
```
```coffee
> var b = 3
3
```
```coffee
> a or b and b or a
true
```


You can reverse a value using the `not` operator:

_Example with numbers:_
```coffee
> not 1
0
```
```coffee
> not 0
1
```
### Not
You can reverse a value using the `not` operator.

_Example with variables:_
```coffee
> var a = 2
2
```
```coffee
> var b = 2
2
```
```coffee
> not a - b
1
```
