# Vector drawing

## Technical requirements

The **kendo.ui.VectorDrawing** widget shall be built with jQuery and Kendo UI professional only, especially using the kendo drawing API. No third party library should be used including D3, RaphaelJS or else.

**kendo.ui.VectorDrawing** is a custom widget as described in the [Kendo UI docs](http://docs.telerik.com/kendo-ui/intro/widget-basics/create-custom-kendo-widget).

The widget targets all web browsers and mobile devices supported by jQuery and Kendo UI (latest versions).

Code should lint with ESLint as we will switch from JSHINT + JSCS.

Check our [coding guidelines about asserts, comments and logs](https://github.com/kidoju/Kidoju-Widgets/wiki/Contributing-Guidelines).

VERY IMPORTANT: We have a specific technical requirements that the widget should support being embedded in a scaled div (See CSS 2D Transforms), so mouse coordinates should be converted into **scaled** drawing surface coordinates. 

## Functional requirements

### Drawing surface and toolbar

The vector drawing widget is actually two widgets:
- a drawing surface which can be embedded in a scaled div,
- a drawing toolbar which can be located anywhere on the page by targeting a CSS selector.

The drawing surface receives mouse/touch events and displays the drawing. In the following requirements:
- **mousedown** is actually *mousedown* or *touchstart*,
- **mousemove** is actually *mousemove* or *touchmove*,
- **mouseup** is actually *mouseup* or *touchend*,
considering this widget will not support multitouch (only single touch).

The toolbar comprises the following tools:

- Selection tool
- Pen tool
- Line tool
- Shape tool
- Image tool
- Stroke (border) color tool
- Stroke (border) width tool
- Stroke (border) dash type tool
- Fill color tool
- Opacity tool
- Text size tool
- Text font tool
- Grid tool
- Arrange tool (bring to front, send to back)
- Delete tool

Any of these tools can be hidden.

### Selection tool

The selection tool selects any kendo ui drawing element (circle, image, path, rect, text) on the drawing surface and displays a bounding box (rectangle) with 9 handles (n, s, e, w, ne, nw, se, sw + a rotation handle).

Dragging the bounding box after a mousedown inside it translates the element on the drawing surface. 
Dragging the rotation handle rotates the drawing element on the surface by the angle formed between the lines
- element center to handle center
- element center to the surface point under mouseup
Dragging any of the ne, nw, se or sw handles resizes the element on the surface proportionally and the drawing element expands or reduces in size between the handle that is moved and the diagonally opposite handle which should not move. 
Dragging any of the n, s, e and w handles should resize the element respectively on the n-s or w-e axis between the handle that is move and the opposite handle which should not move.

Any selection should update the toolbar with the formatting configuration of the selected element (stroke, fill and font). When not set, default options should apply.

Note that the handle box (including handles) should be translated (moved), scaled (resized) and rotated with the corresponding element. In particular we do not want't the behavior of https://www.autodraw.com/ where the handle box does not rotate with the corresponding element.

Such interactions are well known and can be experienced on many web sites including Google Docs slide presentations. The only difference is we want the corner (nw, sw, ne, se) handles to resize elements proportionally as in http://zwibbler.com/ where as the other handles (n, s, e, w) allow resizing without keeping proportions.

### Pen tool

The pen tool is for free drawing. It is largely implemented in the existing prototype.

When the pen tool is selected in the toolbar:
- **mousedown** on the drawing surface starts a path (path.moveTo)
- **mousemove** on the drawing surface continues the path (path.lineTo)
- **mouseup** on the drawing surface ends the path and displays a dialog box: Close this path? YES/NO.

Note: We are not found of the dialog box and we are open to suggestions as regards optionally closing paths to fill them with color.

Path is drawn with current format configuration options for stroke and fill.

Paths are simplified and smoothed on mouseup. If algorithms implemented in *kendo.drawing.pathex* are idempotent maybe this can be done one mousemove for a better user experience.

After drawing a path with the pen tool (mouseup), the path is selected and the handle box is displayed around it.

### Line tool

The line tool is for drawing shapes made of straight lines.

When the line tool is selected in the toolbar:
- **mousedown** on the drawing surface starts a line (path.moveTo)
- **mousemove** does nothing,
- **mouseup** does nothing,
- another **mousedown** after 300ms (click) or more than 10px away starts a new line (line to)
Mousedown within 300ms (double click) and within 10px ends the path.

Path is drawn with current format configuration options for stroke and fill.

A message box asks "close the path?" (Or maybe there is a better solution - TBC)

After drawing line path is selected.

When the selection tool is selected in the toolbar:
mousedown draws handles

### Path modification tool

Although mentioned here, the path modification tool is not part of the toolbar. It is activated by double clicking (double tapping) a path. A double click can be handled as two mousedown events within 300ms (on the same drawing element or alternatively within a radius of the first mousedown event).

The path modification tool selects a path (nothing occurs with other elements including images and text) and displays handles on all anchors as in 

### Shape tool

The shape tool is for adding shapes.

The shape tool displays a pop up with a list of shapes. Clicking one of these shapes adds it to the drawing surface.



### Image tool

The image tool is for embedding images.



### Text tool




### Stroke (border) color tool
### Stroke (border) width tool
### Stroke (border) dash type tool
### Fill color tool
### Opacity tool
### Text size tool
### Text font tool
### Arrange tool (bring to front, send to back)



### Grid tool (snapping)

### Delete tool


### Enable/disable



## Technical Architecture

### General



### Toolbar

### 


The general architecture of an mvvm kendo ui widget is:
On mouse down and mouse mouse, draw on screen,
On mouse up, persist to bound observable which should trigger the refresh method.

Value or source binding.


Keyboard events

Keyboard events are only relevant in selection mode.

Del deletes selected element,
Arrows move selected element,
Shift + arrows resize selected element around center,
Alt/options + r and Page up rotate elements counter clockwise
r and page down rotate elements clockwise
Plus (+) bring an element forward
Minus (-) sends en element backward

Any doubt, consider in the following order:
Adobe comp on iOS
adobe illustrator.

## For future reference

### Opacity

The opacity in the toolbar applies to the drawing element (stroke and fill). In the future, we might want to apply opacity either to the stroke or to the fill or both.

### Other stroke options

Kendo UI allows other stroke options which we might want to implement in the future, including lineCap and lineJoin. See 
http://docs.telerik.com/kendo-ui/api/javascript/drawing/stroke-options.

### Image editor

We need to be able to edit images in the asset manager, including resizing and cropping images. It is not yet clear whether this is the purpose of this widget or another widget.

