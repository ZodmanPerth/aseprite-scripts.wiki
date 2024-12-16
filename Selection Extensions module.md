# Selection Extensions Module

Contains functions for working with selections in Aseprite scripts.






<br></br>
# Functions

The following functions are available in this module:

<br></br>
## iterateSelection

Iterates the points of the selection and calls the passed `doWorkOnPoint` with each point.

### Example

```lua
selection = sprite.selection
if selection.isEmpty then return app.alert("there are no pixels selected") end
stringX = dofile("modules/stringExtensions.lua")
```
```lua
selectionX.iterateSelection(stringX.printPoint)
```
