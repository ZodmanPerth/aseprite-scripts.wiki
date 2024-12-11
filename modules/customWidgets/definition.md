# Custom Widgets Module

Contains custom widgets that can be used on a canvas in a dialog.  Kudos for the idea goes to the Aseprite team's [Custom Widget Example](https://github.com/aseprite/Aseprite-Script-Examples/blob/main/Custom%20Widgets.lua).

<br></br>
# Usage

Widgets are painted on a custom canvas on the dialog.  You must consume the `onPaint`, `onMouseMove`, `onMouseDown`, and `onMouseUp` events of the canvas and call the corresponding functions on this module.
You can use the `dialogBinding` function of the binding extensions module to bind these events for you.

Add widgets to the canvas using the "add.." functions.  Each has their own parameters.

`dialog.data` has an issue that prevents adding the state of custom widgets to it in a usable manner
(see [Issue #4707](https://github.com/aseprite/aseprite/issues/4707) for issue description).
To get `dialog.data` that includes the data from this module, call `getDialogData`.

### Example

_Example code extracted from [Colour selected pixels script](https://github.com/ZodmanPerth/aseprite-scripts/blob/master/scripts/Colour%20selected%20pixels.lua)._





Import the modules and create a binding for use during configuration:
```lua
---- import modules
bindingX = dofile("modules/bindingExtensions.lua")
customWidgets = dofile("modules/customWidgets.lua")

---- names
local rgbaWidgetName = "rgba"
local OkButtonName = "Ok"

---- create a binding of the dialog to the custom widgets module
local dialogBinding = bindingX.dialogBinding()
```



Configure the dialog binding and create custom widgets:
```lua
-- create Dialog global
dialog = Dialog { title = "Pixel Colour"}

-- canvas
-- this will host the custom widgets
dialog:canvas {
    width = minimumCanvasWidth,
    height = minimumCanvasHeight,
    onpaint = dialogBinding.onPaint,
    onmousemove = dialogBinding.onMouseMove,
    onmousedown = dialogBinding.onMouseDown,
    onmouseup = dialogBinding.onMouseUp,
}

-- Add custom widgets
customWidgets.addLabel("set/adjust channel value", 0, 2)
customWidgets.addLabel("channel:", 0, 19)
customWidgets.addLabel("operation:", 0, 32)

local rgba = customWidgets.addRGBAWidget(rgbaWidgetName, 49, 15)

-- Hook custom widget event handlers.
-- This is where the UI functionality of this script is tied in to the dialog.
rgbaOperationButton = rgba.operationButton
rgbaOperationButton.onclick = onOperationButtonToggled
rgba.rChannelButton.onclick = onValueChange
rgba.gChannelButton.onclick = onValueChange
rgba.bChannelButton.onclick = onValueChange
rgba.aChannelButton.onclick = onValueChange

-- set initial state
setDialogState(absoluteSliderName, relativeSliderName, dialog.data[absoluteSliderName])
onValueChange()
```



Process the results of the dialog using the extended data which contains the custom widget data:
```lua
-- get the extended results of the dialog
local dialogData = customWidgets.getDialogData()

-- exit if the user cancelled
if not dialogData[OkButtonName] then return end
```



<br></br>
# Demos

### Features
<img src="../../assets/screenshots/colour-selected-pixels/demo.gif?v2024-12-08" style="margin-left:20;width:100%;max-width:400">

### Tooltips
<img src="../../assets/screenshots/colour-selected-pixels/tooltips.gif?v2024-12-08" style="margin-left:20;width:100%;max-width:400">

<br></br>
# Widgets

All widgets can have custom names.  If you don't provide a name, one will be provided for you.


### [Label](functions.md/#label)
Places text at a specified position on the canvas.  Returns a state table.

### [Button](functions.md/#button)
Adds a button with defined text, width,  and height at a position on the canvas.  Returns a state table.  
Can be a normal button or a toggle button.  
Can define tooltip(s) to display when the user hovers over the button.  
Toggle buttons can have 2 tooltips (one for each toggle state).  
Can set the `onClick` function.

### [RGBA](functions.md/#rgba)
A cluster of 4 toggle buttons labelled "R", "G", "B", and "A" with an "operation" toggle
button underneath.  Toggle state, tooltips, and text on toggle buttons can be preconfigured - use the
functions `getRGBAToggleState()`, `getRGBATooltipText()`, and `getRGBAToggleText()` to get
the default values that can be adjusted and passed into the function.

### [Tooltip](functions.md/#tooltip)
A tooltip to display over custom widgets.  Only one tooltip can be displayed at a time.  
Tooltips are currently only configurable as part of custom widgets.  
A triangular notch on the tooltip is shown in the horizontal center pointing down.  
The body of the tooltip will be moved horizontally to ensure the whole tooltip fits on the canvas if possible.









