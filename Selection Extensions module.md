Functions for working with selections in Aseprite scripts.






<br></br>
# Functions

The functions provided by this module are listed below.

<br></br>
## iterateSelection

Iterates the points of the selection and calls the passed `doWorkOnPoint` function with each point.

### Usage

```lua
selectionX.iterateSelection(doWorkOnPoint)
```

### Arguments

`doWorkOnPoint` is a  function that takes a [`Point`](https://www.aseprite.org/api/point#point) as a parameter and is executed on every point of the [`Sprite.selection`](https://www.aseprite.org/api/sprite#spriteselection).

### Example

```lua
selection = sprite.selection
if selection.isEmpty then return app.alert("there are no pixels selected") end

selectionX.iterateSelection(stringX.printPoint)
```
