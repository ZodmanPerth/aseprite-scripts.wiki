Allows adding custom widgets to a canvas on a dialog.  
All widgets can have custom names.  In most cases the name is optional - if you don't provide a name one will be provided for you.

<br></br>
# Assumptions

* expects a global Dialog `dialog` to be defined.


<br></br>
# Usage

Widgets are painted on a custom canvas on the dialog.  You must consume the [`onPaint`](https://www.aseprite.org/api/dialog#dialogcanvas), [`onMouseMove`](https://www.aseprite.org/api/dialog#dialogcanvas), [`onMouseDown`](https://www.aseprite.org/api/dialog#dialogcanvas), and [`onMouseUp`](https://www.aseprite.org/api/dialog#dialogcanvas) events of the canvas and call the corresponding functions on this module.
You can use the [`dialogBinding`](https://github.com/ZodmanPerth/aseprite-scripts/wiki/Binding-extensions-module#dialogbinding) function of the [binding extensions](https://github.com/ZodmanPerth/aseprite-scripts/wiki/Binding-extensions-module) module to bind these events for you.


Add widgets to the canvas using the `add..` functions.  Each has their own parameters.

`dialog.data` has an issue that prevents adding the state of custom widgets to it in a usable manner
(see [Aseprite issue #4707](https://github.com/aseprite/aseprite/issues/4707) for issue description).
To get `dialog.data` that includes the data from this module, call [`getDialogData`](#getdialogdata).





<br></br>
## Label

### addLabel()
Places text at a specified position on the canvas.  Returns a state table.

### Usage

```lua
customWidgets.addLabel(text, x, y, [name])
```

| Argument | Description                                    |
| -------- | ---------------------------------------------- |
| text     | the text to write                              |
| x        | the x position on the canvas to write the text |
| y        | the y position on the canvas to write the text |
| name     | (optional) the name of the label (for lookups) |


### Example
```lua
customWidgets.addLabel("my label", 10, 20)
```
```lua
customWidgets.addLabel("my label", 10, 20, "myLabel")
```




<br></br>
## Button

### addButton()


Adds a button with defined text, width,  and height at a position on the canvas.  Returns a state table.  
Can be a normal button or a toggle button.  
Can define tooltips to display when the user hovers over the button.  
Toggle buttons can have 2 tooltips (one for each toggle state).  
Can set the [`onClick`](https://www.aseprite.org/api/dialog#dialogbutton) function.  

### Usage
```lua
customWidgets.addButton(args)
```

### Arguments

`args` is a table with the following properties:
| Argument                                                      | Description                                                                                                                                        |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| buttonType                                                    | The type of button. _`["button","toggle"]`_                                                                                                        |
| toggled                                                       | The value of a toggle button _`[true, false]`_                                                                                                     |
| text                                                          | The text on the button.<br>For toggle buttons, can be a string or a table _`{ "toggle off text", "toggle on text" }`_                              |
| x                                                             | The x position of the button on the canvas                                                                                                         |
| y                                                             | The y position of the button on the canvas                                                                                                         |
| width                                                         | The width of the button                                                                                                                            |
| height                                                        | The height of the button                                                                                                                           |
| tooltipText                                                   | The text of a tooltip on the button.<br>For toggle buttons, can be a string or a table _`{ "toggle off tooltip text", "toggle on tooltip text" }`_ |
| parentName                                                    | The name of the parent control (if there is one)                                                                                                   |
| name                                                          | The name of the button                                                                                                                             |
| [`onClick`](https://www.aseprite.org/api/dialog#dialogbutton) | The function to call when the button is clicked                                                                                                    |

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

### addRGBAWidget()

Adds a cluster of 4 toggle buttons labelled "R", "G", "B", and "A" with an "operation" toggle
button underneath.  Text, tooltips, and the initial toggle state of toggle buttons can be preconfigured - use the
functions [`getRGBAToggleState()`](#getrgbatogglestate), [`getRGBATooltipText()`](#getrgbatooltiptext), and [`getRGBAToggleText()`](#getrgbatoggletext) to get the default values that can be adjusted and passed into the function.

### Usage

```lua
customWidgets.addRGBAWidget(name, x, y, toggleState, toggleText, tooltipText)
```

### Arguments

| Argument    | Description                                                                                                                                                          |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| name        | The name of the RGBA control                                                                                                                                         |
| x           | The x position of the button on the canvas                                                                                                                           |
| y           | The y position of the button on the canvas                                                                                                                           |
| toggleState | A table of boolean values for the RGBA widget state keyed with "r", "g", "b", and "a"                                                                                |
| toggleText  | A table of strings or tables for the text on the toggle buttons keyed with "r", "g", "b", "a", and "operations".<br>e.g. _`{ "toggle off text", "toggle on text" }`_ |
| tooltipText | The text of a tooltip on the button                                                                                                                                  |

### Example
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

### addTooltip()

> &nbsp;  
> Tooltips are currently only configurable as part of custom widgets.  
> &nbsp;  

A tooltip to display over custom widgets.  Only one tooltip can be displayed at a time.  
A triangular notch on the tooltip is shown in the horizontal center pointing down.  
The body of the tooltip will be moved horizontally to ensure the whole tooltip fits on the canvas if possible.
The tooltip will hide once the mouse moves off the control, or after a short period of time.

> &nbsp;  
> To ensure the tooltip with the largest width can be displayed, configure the canvas to a minimum width.  
> &nbsp;  

> &nbsp;  
> To ensure the tooltip can appear above your widget, configure the canvas to a minimum height and allow sufficient
> space above your widgets on the canvas.  
> &nbsp;  

### Usage

```lua
customWidgets.addTooltip(text, x, y)
```

| Argument | Description                                           |
| -------- | ----------------------------------------------------- |
| text     | the text to write                                     |
| x        | the x position on the canvas to the tooltip points to |
| y        | the y position on the canvas to the tooltip points to |



<br></br>
# Other functions


Apart from the functions that create widgets above, this module provides additional functions.



<br></br>
## getDialogData

Gets the extended data of the dialog including the data for custom widgets.  
`dialog.data` has an issue that prevents it to be used for this purpose with custom widgets.  
See [Aseprite issue #4707](https://github.com/aseprite/aseprite/issues/4707).

### Usage

```lua
customWidgets.getDialogData()
```

### Sample Output

The following shows some sample output from `getDialogData` on the [`Custom widgets module`](https://github.com/ZodmanPerth/aseprite-scripts/wiki/Custom-widgets-module) using [`stringX.dumpTable`](https://github.com/ZodmanPerth/aseprite-scripts/wiki/String-extensions-module#dumptable).  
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
## getRGBAToggleState

The default toggle state of an RGBA widget.  Can be used to create custom configuration for an RGBA widget.

### Usage

```lua
local defaultRgbaToggleState = customWidgets.getRGBAToggleState()
```



<br></br>
## getRGBAToggleText

The default text of an RGBA widget.  Can be used to create custom configuration for an RGBA widget.

### Usage

```lua
local defaultRgbaToggleText = customWidgets.getRGBAToggleText()
```



<br></br>
## getRGBATooltipText
The default tooltip text of an RGBA widget.  Can be used to create custom configuration for an RGBA widget.

### Usage

```lua
local defaultRgbaTooltipText = customWidgets.getRGBATooltipText()
```






<br></br>
# Event handlers

These event handlers must be called from the corresponding event handlers for the dialog canvas to which custom widgets have been added to.  Alternatively use the [`dialogBinding`](https://github.com/ZodmanPerth/aseprite-scripts/wiki/Binding-extensions-module#dialogbinding) function of the [binding extensions](https://github.com/ZodmanPerth/aseprite-scripts/wiki/Binding-extensions-module) module to simplify this process.



<br></br>
## onPaint
Call this from the [`onPaint`](https://www.aseprite.org/api/dialog#dialogcanvas) event of the canvas that consumes custom widgets.

### Usage
```lua
customWidgets.onPaint(ev, maxWidth, maxHeight)
```

| Argument  | Description                                                                                                         |
| --------- | ------------------------------------------------------------------------------------------------------------------- |
| ev        | the `GraphicsContext` parameter from the [`Canvas.onPaint`](https://www.aseprite.org/api/dialog#dialogcanvas) event |
| maxWidth  | the maximum width of the canvas                                                                                     |
| maxHeight | the maximum height of the canvas                                                                                    |

### Example
```lua
dialog:canvas {
    onpaint = dialogBinding.onPaint,
}
```
```lua
dialog:canvas {
    onpaint = function () customWidgets.onPaint(ev, gc.width, gc.height) end,
}
```


<br></br>
## onMouseMove
Call this from the [`onMouseMove`](https://www.aseprite.org/api/dialog#dialogcanvas) event of the canvas that consumes custom widgets.

### Usage
```lua
customWidgets.onMouseMove(ev)
```

| Argument | Description                                                                                                         |
| -------- | ------------------------------------------------------------------------------------------------------------------- |
| ev       | the `GraphicsContext` parameter from the [`Canvas.onMouseMove`](https://www.aseprite.org/api/dialog#dialogcanvas) event |

### Example
```lua
dialog:canvas {
    onmousemove = dialogBinding.onMouseMove,
}
```


<br></br>
## onMouseDown
Call this from the [`onMouseDown`](https://www.aseprite.org/api/dialog#dialogcanvas) event of the canvas that consumes custom widgets.

### Usage
```lua
customWidgets.onMouseDown(ev)
```

| Argument | Description                                                                                                         |
| -------- | ------------------------------------------------------------------------------------------------------------------- |
| ev       | the `GraphicsContext` parameter from the [`Canvas.onMouseDown`](https://www.aseprite.org/api/dialog#dialogcanvas) event |

### Example
```lua
dialog:canvas {
    onmousedown = dialogBinding.onMouseDown,
}
```


<br></br>
## onMouseUp
Call this from the [`onMouseUp`](https://www.aseprite.org/api/dialog#dialogcanvas) event of the canvas that consumes custom widgets.

### Usage
```lua
customWidgets.onMouseUp(ev)
```

| Argument | Description                                                                                                         |
| -------- | ------------------------------------------------------------------------------------------------------------------- |
| ev       | the `GraphicsContext` parameter from the [`Canvas.onMouseUp`](https://www.aseprite.org/api/dialog#dialogcanvas) event |

### Example
```lua
dialog:canvas {
    onmouseup = dialogBinding.onMouseUp,
}
```