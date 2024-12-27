Helper functions that extend the available Lua functions for use in Aseprite scripts.  



<br></br>
# Functions

The functions provided by this module are listed below.

<br></br>
## clamp
Returns a value closest to the range between a minimum and maximum value.  
If the value is already on or in the range, the same value is returned.

### Usage
```lua
local value = luaX.clamp(value, min, max)
```

### Arguments
| Argument | Description                                        |
| -------- | -------------------------------------------------- |
| value    | the value to clamp                                 |
| min      | the lowest allowed value - the bottom of the range |
| max      | the highest allowed value -  the top of the range  |

### Examples
```lua
print(luaX.clamp(-5, 1, 5)) -- prints "1"
print(luaX.clamp(15, 1, 5)) -- prints "5"
print(luaX.clamp( 1, 1, 5)) -- prints "1"
print(luaX.clamp( 5, 1, 5)) -- prints "5"
print(luaX.clamp( 2, 1, 5)) -- prints "2"
```



<br></br>
## ternary
Returns one of two values depending on the boolean value of a condition.  

### Usage 
```lua
local value = luaX.ternary(condition, trueValue, falseValue)
```

### Arguments
| Argument   | Description                                                   |
| ---------- | ------------------------------------------------------------- |
| condition  | an expression that evaluates to `true` or `false`             |
| trueValue  | the value to return when the `condition` evaluates to `true`  |
| falseValue | the value to return when the `condition` evaluates to `false` |

<br></br>
> [!WARNING]  
> When providing expressions as the `trueValue` or `falseValue`, be aware that both will be evaluated regardless
> of the value of the `condition`.  This may cause negative performance impacts on your code.  Be aware of this 
> when calling with expressions that are costly to calculate.  

<br></br>

### Example
```lua
local value = 5
print(luaX.ternary(value < 10, "yes", "no")) -- prints "yes"
print(luaX.ternary(value > 10, "yes", "no")) -- prints "no"
```