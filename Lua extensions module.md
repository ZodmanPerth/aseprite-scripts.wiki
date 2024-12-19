This module contains helper functions that extend the available Lua functions for use in Aseprite scripts.  



<br></br>
# Functions

The functions provided by this module are listed below.

<br></br>
## clamp
Returns a value closest to the range between a minimum and maximum value.  
If the value is already on or in the range, the same value is returned.

### Usage
```lua
luaX.clamp(value, min, max)
```

| Argument | Description                                        |
| -------- | -------------------------------------------------- |
| value    | the value to clamp                                 |
| min      | the lowest allowed value - the bottom of the range |
| max      | the highest allowed value -  the top of the range  |
|          |                                                    |

### Examples
```lua
print(luaX.clamp(-5,1,5)) -- prints "1"
print(luaX.clamp(15,1,5)) -- prints "5"
print(luaX.clamp( 1,1,5)) -- prints "1"
print(luaX.clamp( 3,1,5)) -- prints "3"
```



<br></br>
## ternary
Returns either the `trueValue` or the `falseValue`, depending on the condition value.  

> &nbsp;  
> WARNING   
> When providing expressions as the `trueValue` or `falseValue`, be aware that both will be evaluated regardless
> of the value of the `condition`.  This will have negative performance impacts on your code.  
> &nbsp;  

### Usage 
```lua
luaX.ternary(condition, trueValue, falseValue)
```

| Argument   | Description                                                   |
| ---------- | ------------------------------------------------------------- |
| condition  | an expression that evaluates to `true` or `false`             |
| trueValue  | the value to return when the `condition` evaluates to `true`  |
| falseValue | the value to return when the `condition` evaluates to `false` |
|            |                                                               |


### Example
```lua
local value = 5
print(luaX.ternary(value < 10, "yes", "no")) -- prints "yes"
print(luaX.ternary(value > 10, "yes", "no")) -- prints "no"
```