Bird Lang supports conditionnal statements with the following keywords:
- if
- else
- elseif

### if
Use the `if` statement to specify a block of code to be executed if a condition is `true`:

_Example:_
```js
> if 1 < 2 then true
true
```

### else
Use the `else` statement to specify a block of code to be executed if the condition is `false`:

_Example:_
```js
> if 1 > 2 then true else false
false
```

### elseif 
Use the `elseif` statement to specify a new condition if the first condition is `false`:

_Example:_
```cpp
> if 1 == 2 then true elseif 2==2 then 2 else false
2
```