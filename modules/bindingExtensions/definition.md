# Binding Extensions Module

Contains functions for binding two UI controls together in Aseprite scripts.  
These binding functions are used to simplify dialog development by hiding code that ensures pairs of controls stay in sync without polluting the main script.




<br></br>
# Assumptions

* Expects a global Dialog `dialog` to be defined.  
* Expects the custom widgets module `customWidgets` to be defined.






<br></br>
# Functions

The following functions are available in this module:

<br></br>
## dialogBinding

Creates a binding between a canvas and a dialog and store the result table.
When defining the canvas containing the customWidgets, hook the canvas events to the functions in the result table.

### Example
```lua
bindingX = dofile("modules/bindingExtensions.lua")
customWidgets = dofile("modules/customWidgets.lua")

local dialogBinding = bindingX.dialogBinding()
```

```lua
dialog:canvas {
   ...
   onpaint = dialogBinding.onPaint,
   onmousemove = dialogBinding.onMouseMove,
   onmousedown = dialogBinding.onMouseDown,
   onmouseup = dialogBinding.onMouseUp,
   ...
}
```



<br></br>
## sliderNumberBinding

Creates a binding between a slider and number text box on a dialog.  
Passing the name of the slider and number text box.  
 Store the result table.  

When defining the slider on the Dialog, hook the `onchange` event to `onSliderChange` in the result table.  
When defining the number text box on the Dialog, hook the `onchange` event to `onNumberChange` in the result table.

### Example

```lua
local sliderName = "slider"
local numberName = "number"
local sliderNumberBinding = bindingX.sliderNumberBinding(sliderName, numberName)
```
```lua
dialog:slider {
   ...
   id = sliderName,
   onchange = function () sliderNumberBinding.onSliderChange() end,
   ...
}
```
```lua
dialog:number {
   ...
    id = numberName,
    onchange = function () sliderNumberBinding.onNumberChange() end,
   ...
}
```

