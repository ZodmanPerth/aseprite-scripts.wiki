Functions for working with selections in Aseprite scripts.






<br></br>
# Functions

The functions provided by this module are listed below.

<br></br>
## iterateSelection

Iterates the points of the selection and calls the passed `doWorkOnPoint` with each point.

### Usage

```lua
selectionX.iterateSelection(doWorkOnPoint)
```

### Arguments

| Argument      | Description                                                                                                                                    |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| doWorkOnPoint | A function that takes a [`Point`](https://www.aseprite.org/api/point#point) as a parameter and executes on every point of the sprite selection |

### Example

```lua
selection = sprite.selection
if selection.isEmpty then return app.alert("there are no pixels selected") end

selectionX.iterateSelection(stringX.printPoint)
```
