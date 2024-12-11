# Lua Extensions Module

Contains helper functions that extend the Lua functions available in in Aseprite scripts.  



<br></br>
# Functions

The following functions are available in this module:

<br></br>
## clamp
Returns a value closest to the range between a minimum and maximum value.  
If the value is already on or in the range, the same value is returned.

### Example
```lua
print(luaX.clamp(-5,1,5)) -- prints "1"
print(luaX.clamp(15,1,5)) -- prints "5"
print(luaX.clamp( 1,1,5)) -- prints "1"
print(luaX.clamp( 3,1,5)) -- prints "3"
```



<br></br>
## ternary
Returns either the trueValue or the falseValue, depending on the condition value.

### Example
```lua
local value = 5
print(luaX.ternary(value < 10, "yes", "no")) -- prints "yes"
print(luaX.ternary(value > 10, "yes", "no")) -- prints "no"
```