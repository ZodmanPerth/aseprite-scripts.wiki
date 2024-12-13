# Widgets

All widgets can have custom names.  If you don't provide a name, one will be provided for you.

## Usage

Widgets are painted on a custom canvas on the dialog.  You must consume the `onPaint`, `onMouseMove`, `onMouseDown`, and `onMouseUp` events of the canvas and call the corresponding functions on this module.
You can use the `dialogBinding` function of the binding extensions module to bind these events for you.

Add widgets to the canvas using the "add.." functions.  Each has their own parameters.

`dialog.data` has an issue that prevents adding the state of custom widgets to it in a usable manner
(see [Issue #4707](https://github.com/aseprite/aseprite/issues/4707) for issue description).
To get `dialog.data` that includes the data from this module, call `getDialogData`.





<br></br>
## Label
Places text at a specified position on the canvas.  Returns a state table.
```lua
customWidgets.addLabel("my label", 10, 20)
```




<br></br>
## Button
Adds a button with defined text, width,  and height at a position on the canvas.  Returns a state table.  
Can be a normal button or a toggle button.  
Can define tooltip(s) to display when the user hovers over the button.  
Toggle buttons can have 2 tooltips (one for each toggle state).  
Can set the `onClick` function.  

### Arguments

`args` is a table with the following properties:
| Argument    | Description                                                                                                |
| ----------- | ---------------------------------------------------------------------------------------------------------- |
| buttonType  | The type of button. _`["button","toggle"]`_                                                                |
| toggled     | The value of a toggle button _`[true, false]`_                                                             |
| text        | The text on the button.                                                                                    |
|             | For toggle buttons, can be a string or a table _`{ "toggle off text", "toggle on text" }`_                 |
| x           | The x position of the button on the canvas                                                                 |
| y           | The y position of the button on the canvas                                                                 |
| width       | The width of the button                                                                                    |
| height      | The height of the button                                                                                   |
| tooltipText | The text of a tooltip on the button                                                                        |
|             | For toggle buttons, can be a string or a table _`{ "toggle off tooltip text", "toggle on tooltip text" }`_ |
| parentName  | The name of the parent control (if there is one)                                                           |
| name        | The name of the button                                                                                     |
| onclick     | The function to call when the button is clicked                                                            |

### Examples

```lua
local normalButton =  addButton
({
    buttonType = "button",
    name = "myButton",
    text = "My Button",
    x = 100,
    y = 40,
    width = 200,
    height = 80,
    tooltipText = "a button does does something",
    onclick = function () { print("clicked") } end,
})
```

```lua
local toggleButton =  addButton
({
    buttonType = "toggle",
    toggled = false,
    name = "myToggleButton",
    text = { "off", "on" },
    x = 100,
    y = 40,
    width = 200,
    height = 30,
    tooltipText = { "the button is toggled off", "the button is toggled on" },
    onclick = function () { print("clicked") } end,
})
```



<br></br>
## RGBA
A cluster of 4 toggle buttons labelled "R", "G", "B", and "A" with an "operation" toggle
button underneath.  Toggle state, tooltips, and text on toggle buttons can be preconfigured - use the
functions `getRGBAToggleState()`, `getRGBATooltipText()`, and `getRGBAToggleText()` to get
the default values that can be adjusted and passed into the function.

### Arguments

| Argument    | Description                                                                           |
| ----------- | ------------------------------------------------------------------------------------- |
| name        | The name of the RGBA control                                                          |
| x           | The x position of the button on the canvas                                            |
| y           | The y position of the button on the canvas                                            |
| toggleState | A table of boolean values for the RGBA button state keyed with "r", "g", "b", and "a" |
| toggleText  | A table of strings or tables for the text on the toggle buttons keyed with            |
|             | "r", "g", "b", "a", and "operations".                                                 |
|             | e.g. _`{ "toggle off text", "toggle on text" }`_                                      |
| tooltipText | The text of a tooltip on the button                                                   |


```lua
local rgba = customWidgets.addRGBAWidget(rgbaWidgetName, 49, 15)
```

```lua
local rgbaToggleState = customWidgets.getRGBAToggleState()
local rgbaToggleText = customWidgets.getRGBAToggleText()
local rgbaTooltipText = customWidgets.getRGBATooltipText()

rgbaToggleState.g = true
rgbaToggleText.b = "b"
rgbaTooltipText.r = "Red only"

local rgba = customWidgets.addRGBAWidget(rgbaWidgetName, 49, 15, rgbaToggleState, rgbaToggleText, rgbaTooltipText)
```


<br></br>
## Tooltip
A tooltip to display over custom widgets.  Only one tooltip can be displayed at a time.  
Tooltips are currently only configurable as part of custom widgets.  
A triangular notch on the tooltip is shown in the horizontal center pointing down.  
The body of the tooltip will be moved horizontally to ensure the whole tooltip fits on the canvas if possible.






<br></br>
# Other functions


Apart from the functions that create widgets above, this module provides additional functions.


## getDialogData
Gets the extended data of the dialog including the data for custom widgets.  
`dialog.data` has an issue that prevents it to be used for this purpose with custom widgets.  
See https://github.com/aseprite/aseprite/issues/4707.

## getRGBAToggleState
The default toggle state of an RGBA widget.  Can be used to create custom configuration to an RGBA button.

## getRGBAToggleText
The default text of an RGBA widget.  Can be used to create custom configuration to an RGBA button.

## getRGBATooltipText
The default tooltip text of an RGBA widget.  Can be used to create custom configuration to an RGBA button.








<br></br>
# Event handlers

These event handlers must be called from the corresponding event handlers for the dialog canvas to which custom widgets have been added to.  Alternatively use the `dialogBinding` in the binding extensions module to simplify this process.


## onPaint
Call this from the onPaint event of the canvas that consumes custom widgets.

## onMouseMove
Call this from the onMouseMove event of the canvas that consumes custom widgets.

## onMouseDown
Call this from the onMouseDown event of the canvas that consumes custom widgets.

## onMouseUp
Call this from the onMouseUp event of the canvas that consumes custom widgets.