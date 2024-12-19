# String Extensions Module

Contains functions for working with strings in Aseprite scripts.






<br></br>
# Functions

The following functions are available in this module:



<br></br>
## concatWithCommas

Returns all the passed strings concatenated together with "," as a separator.

### Example
```lua
local someValue = "Carl"
print(stringX.concatWithCommas("hello", someValue, 4.tostring())) -- prints "hello,Carl,4"
```




<br></br>
## concatWithSeparator

Returns all the passed strings concatenated together with the first parameter as a separator.

### Example
```lua
local someValue = "Carl"
print(stringX.concatWithCommas("- ", someValue, "hello", 4.tostring())) -- prints "hello- Carl- 4"
```




<br></br>
## dumpTable
Returns the passed table as a multiline and indented string suitable for printing.  
The function is recursive and shows the name and values of the properties, including parsing
embedded tables.  
Names are enclosed in square brackets, strings are enclosed in double quotes, and tables are
enclosed in curly brackets.

### Example
```lua
local dialogData = customWidgets.getDialogData()
print(stringX.dumpTable(dialogData))
```



<br></br>
## dumpColourRGBA
Returns a string representing the red, green, blue, and alpha channels of the passed Colour.  
Values are separated by commas.

### Example
```lua
print(stringX.dumpColourRGBA(Color(5,10,15,20))) -- prints "5,10,15,20"
```



<br></br>
## dumpColourRGBATable
Returns a table containing the RGBA channels and the passed `Color` as properties.  
You can use dumpTable() to print the resulting table.

### Example
```lua
print(stringX.dumpTable(stringX.dumpColorRGBATable(Color(5,10,15,20)))) -- prints the table containing RGBA and colour value of the Color(5,10,15,20).
```



<br></br>
## dumpPointRGBA
Returns a string representing the red, green, blue, and alpha channels of the colour value of 
the passed point.  
Values are separated by commas.

### Example
```lua
print(stringX.dumpPointRGBA(Point(0,0))) -- prints the RGBA colours of the point at 0,0 separated by commas
```



<br></br>
## dumpPointRGBATable
Returns a table containing the RGBA channels and the colour value of the point as properties.  
You can use `dumpTable` to print the resulting table.

### Example
```lua
print(stringX.dumpTable(stringX.dumpPointRGBATable(Point(0,0)))) -- prints the table containing RGBA and colour value of point 0,0
```



<br></br>
## dumpPointPosition
Returns the x and y coordinates of the passed point as a comma separated string.

### Example
```lua
print(stringX.dumpPointPosition(Point(0,0))) -- prints "0,0"
```



<br></br>
## printPoint
Prints the x and y coordinates of the passed point as a comma separated string.  
Can be passed to selectionX.iterateSelection() to print the coordinates of all points in the current selection.

### Example
```lua
stringX.printPoint(Point(0,0)) -- prints "0,0"
```
```lua
selectionX.iterateSelection(stringX.printPoint) -- prints the coordinates of all points in the selection
```




<br></br>
## indent
Returns a string of spaces with the passed length.

### Example
```lua
print(stringX.indent(4)) -- prints "    "
```



<br></br>
## isNilOrWhiteSpace
Returns true if the passed parameter is a string that is either nil or only contains whitespace.

### Example
```lua
print(toString(stringX.isNilOrWhiteSpace("")))   -- prints "true"
```
```lua
print(toString(stringX.isNilOrWhiteSpace(" ")))  -- prints "true"
```
```lua
print(toString(stringX.isNilOrWhiteSpace("hi"))) -- prints "false"
```
```lua
local text = nil
print(toString(stringX.isNilOrWhiteSpace(text))) -- prints "true"
```



<br></br>
## trim
Returns the passed string with all whitespace removed from the start and end.

### Example
```lua
print(stringX.trim(" hello   there   "))   -- prints "hello   there"
```
