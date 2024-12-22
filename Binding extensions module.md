Contains functions for binding two UI controls together in Aseprite scripts.  
These binding functions ensure pairs of controls stay in sync without polluting the main script, keeping the code clean and easy to read.




<br></br>
# Assumptions

* Expects a global Dialog `dialog` to be defined.  
* Expects the custom widgets module [`customWidgets`](https://github.com/ZodmanPerth/aseprite-scripts/wiki/Custom-widgets-module) to be defined.






<br></br>
# Functions

The functions provided by this module are listed below.

<br></br>
## dialogBinding

Creates a binding between a canvas and a dialog and returns a result table.
When defining the canvas containing the customWidgets, hook the [canvas events](https://www.aseprite.org/api/dialog#dialogcanvas) to the functions in the result table.

### Usage

```lua
local dialogBinding = bindingX.dialogBinding()
```

### Example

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

Creates a binding between a slider and number text box on a dialog.  Returns a result table.  

When defining the slider on the Dialog, hook the [`onchange`](https://www.aseprite.org/api/dialog#dialogslider) event to `onSliderChange` in the result table.  
When defining the number text box on the Dialog, hook the [`onchange`](https://www.aseprite.org/api/dialog#dialognumber) event to `onNumberChange` in the result table.

### Usage

```lua
local sliderName = "slider"
local numberName = "number"
local sliderNumberBinding = bindingX.sliderNumberBinding(sliderName, numberName)
```

| Argument   | Description                     |
| ---------- | ------------------------------- |
| sliderName | the name of the slider widget   |
| numberName | the name of the number text box |


### Example

```lua
dialog:slider {
   ...
   id = sliderName,
   onchange = function () sliderNumberBinding.onSliderChange() end,
   ...
}

dialog:number {
   ...
    id = numberName,
    onchange = function () sliderNumberBinding.onNumberChange() end,
   ...
}
```

