Functions for working with strings in Aseprite scripts.






<br></br>
# Functions

The functions provided by this module are listed below.



<br></br>
## concatWithCommas

Returns all the passed strings concatenated together with "," as a separator.

### Usage

```lua
stringX.concatWithCommas(...)
```

### Arguments

One or more parameters that evaluate to a string.

### Example
```lua
local someValue = "Carl"
print(stringX.concatWithCommas("hello", someValue, 4.tostring()))
-- prints "hello,Carl,4"
```




<br></br>
## concatWithSeparator

Returns all the passed strings concatenated together with the first parameter as a separator.

### Usage

```lua
stringX.concatWithSeparator(separator, ...)
```

### Arguments

| Argument  | Description                                                                |
| --------- | -------------------------------------------------------------------------- |
| separator | a string that is used to separate the values of the parameters that follow |
| ...       | One or more parameters that evaluate to a string                           |



### Example
```lua
local someValue = "Carl"
print(stringX.concatWithCommas("- ", someValue, "hello", 4.tostring()))
-- prints "hello- Carl- 4"
```




<br></br>
## dumpTable
Returns the passed table as a multiline and indented string suitable for printing.  
The function is recursive and shows the name and values of the properties, including parsing
embedded tables.  
Names are enclosed in square brackets, strings are enclosed in double quotes, and tables are
enclosed in curly brackets.

### Usage

```lua
stringX.dumpTable(o, [indentSize])
```

### Arguments

| Argument   | Description                                       |
| ---------- | ------------------------------------------------- |
| o          | the table to dump as text                         |
| indentSize | (optional) starting indent size (defaults to `0`) |

### Example
```lua
local dialogData = customWidgets.getDialogData()
print(stringX.dumpTable(dialogData))
```

### Sample Output

The following shows some sample output of the [`Custom widgets module`](https://github.com/ZodmanPerth/aseprite-scripts/wiki/Custom-widgets-module) using `dumpTable`.  
In this case:
* the value of the `Ok` button is `true` so the dialog was applied
* the value of the `operation` button is `true`, so an adjustment of 111 (taken from the `relativeSlider`) was applied
* the value of the `r` and `g` buttons are `true`, so the red and green channels of the selection were affected

```lua
{
 [ "absoluteSlider" ] = 183,
 [ "Ok" ] = true,
 [ "number" ] = 111,
 [ "customLabels" ] = 
 {
  [ "label2" ] =  "channel:",
  [ "label1" ] =  "set/adjust channel value",
  [ "label3" ] =  "operation:",
 },
 [ "rgba" ] = 
 {
  [ "r" ] = true,
  [ "operation" ] = true,
  [ "g" ] = true,
  [ "b" ] = false,
  [ "a" ] = false,
 },
 [ "relativeSlider" ] = 111,
 [ "ignoreTransparent" ] = true,
}
```




<br></br>
## dumpColourRGBA
Returns a string representing the red, green, blue, and alpha channels of the passed [`Colour`](https://www.aseprite.org/api/color#color).  
Values are separated by commas.

### Usage

```lua
stringX.dumpColourRGBA(colour)
```

### Arguments

The [`Colour`](https://www.aseprite.org/api/color#color) to get the values of.

### Example
```lua
print(stringX.dumpColourRGBA(Color(5,10,15,20)))
-- prints "5,10,15,20"
```



<br></br>
## dumpColourRGBATable
Returns a table containing the RGBA channels and the passed `Color` as properties.  
You can use [`dumpTable()`](#dumptable) to print the resulting table.

### Usage

```lua
stringX.dumpTable(colour)
```

### Arguments

The [`Colour`](https://www.aseprite.org/api/color#color) to get the values of.

### Example
```lua
print(stringX.dumpTable(stringX.dumpColorRGBATable(Color(5,10,15,20))))
-- prints the table containing RGBA and colour value of the Color(5,10,15,20).
```



<br></br>
## dumpPointRGBA
Returns a string representing the red, green, blue, and alpha channels of the colour value of 
the passed [`Point`](https://www.aseprite.org/api/point#point).  
Values are separated by commas.

### Usage

```lua
stringX.dumpPointRGBA(colour)
```

### Arguments

The [`Colour`](https://www.aseprite.org/api/color#color) to get the values of.

### Example
```lua
print(stringX.dumpPointRGBA(Point(0,0))) -- prints the RGBA colours of the point at 0,0 separated by commas
```



<br></br>
## dumpPointRGBATable
Returns a table containing the RGBA channels and the colour value of the passed [`Point`](https://www.aseprite.org/api/point#point) as properties.  
You can use `dumpTable` to print the resulting table.

### Example
```lua
print(stringX.dumpTable(stringX.dumpPointRGBATable(Point(0,0)))) -- prints the table containing RGBA and colour value of point 0,0
```



<br></br>
## dumpPointPosition
Returns the x and y coordinates of the passed [`Point`](https://www.aseprite.org/api/point#point) as a comma separated string.

### Usage

```lua
stringX.dumpPointPosition(point)
```

### Arguments

The [`Point`](https://www.aseprite.org/api/point#point) to get the coordinates of.

### Example
```lua
print(stringX.dumpPointPosition(Point(0,0)))
-- prints "0,0"
```



<br></br>
## printPoint
A function that prints the x and y coordinates of the passed [`Point`](https://www.aseprite.org/api/point#point) as a comma separated string.  
Can be passed to [`selectionX.iterateSelection()`](https://github.com/ZodmanPerth/aseprite-scripts/wiki/Selection-extensions-module#iterateSelection) to print the coordinates of all points in the current selection.

### Usage

```lua
stringX.printPoint(point)
```

### Arguments

The [`Point`](https://www.aseprite.org/api/point#point) to get the coordinates of.

### Example
```lua
stringX.printPoint(Point(0,0))
-- prints "0,0"
```
```lua
selectionX.iterateSelection(stringX.printPoint)
-- prints the coordinates of all points in the selection
```




<br></br>
## indent
Returns a string of spaces with the passed length.

### Usage

```lua
stringX.indent(size)
```

### Arguments

The number of spaces to return.

### Example
```lua
print(stringX.indent(4))
-- prints "    "
```



<br></br>
## isNilOrWhiteSpace
Returns true if the passed parameter is a string that is either nil or only contains whitespace.

### Usage

```lua
stringX.isNilOrWhiteSpace(s)
```

### Arguments

A string value, or expression that evaluates to a string.

### Example
```lua
print(toString(stringX.isNilOrWhiteSpace("")))
-- prints "true"
```
```lua
print(toString(stringX.isNilOrWhiteSpace(" ")))
-- prints "true"
```
```lua
print(toString(stringX.isNilOrWhiteSpace("hi")))
-- prints "false"
```
```lua
local text = nil
print(toString(stringX.isNilOrWhiteSpace(text)))
-- prints "true"
```



<br></br>
## trim
Returns the passed string with all whitespace removed from the start and end.

### Usage

```lua
stringX.trim(s)
```

### Arguments

A string value, or expression that evaluates to a string.

### Example
```lua
print(stringX.trim(" hello   there   "))
-- prints "hello   there"
```
