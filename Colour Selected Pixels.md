<style>
  img {
    max-width: 36em !important;
  }
</style>

# Description

Provides a dialog for the user to set/adjust the RGBA colour channels of selected pixels on an image.
It was developed mainly as a working example of the RGBA custom widget in the [custom widget module](https://github.com/ZodmanPerth/aseprite-scripts/wiki/Custom-widgets-module).

<br></br>
# Features
* Allows single or multiple selections for modification.
* Pixels with no alpha value (transparent) can be opted in or out of the change (defaults to out).
* The value can be modified with a slider or a numeric text box.
* The dialog remembers and restores the values when toggling between absolute and relative modes.
* The result of the operation are previewed live on the image and can be cancelled.
* The accepted results are undoable/redoable.  Undo history contains a single event for the operation..
* The RGBA and operation buttons on the dialog have tooltips that explain the state of the dialog when hovering.

### Demo

 <!-- <img src="assets/screenshots/colour-selected-pixels/demo.gif?v2024-12-08" > -->
![demo](assets/screenshots/colour-selected-pixels/demo.gif?v2024-12-08)



<br></br>
# Tooltips

Widgets are painted on a custom canvas on the dialog.  You must consume the onPaint, onMouseMove,
onMouseDown, and onMouseUp events of the canvas and call the corresponding functions on this module.
You can use the "dialogBinding" function of the binding extensions module to bind these events for you.

Add widgets to the canvas using the "add.." functions.  Each has their own parameters.

### Demo

<!-- <img src="assets/screenshots/colour-selected-pixels/tooltips.gif?v2024-12-08" > -->
![demo](assets/screenshots/colour-selected-pixels/tooltips.gif?v2024-12-08)



<br></br>
# Dialog data
Aseprite's `dialog.data` has an issue that prevents adding the state of custom widgets to it in a usable manner
(see [Issue #4707](https://github.com/aseprite/aseprite/issues/4707)).  Call [`customWidgets.getDialogData()`](https://github.com/ZodmanPerth/aseprite-scripts/wiki/Custom-widgets-module/#getdialogdata) in the to get a table that includes both the Aseprite `dialog.data` and the data from this module.
