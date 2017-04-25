# Vector drawing

## Technical requirements

The **kendo.ui.VectorDrawing** widget shall be built with jQuery and Kendo UI professional only, especially using the kendo drawing API. No third party library should be used including D3, RaphaelJS or else.

**kendo.ui.VectorDrawing** is a custom widget as described in the [Kendo UI docs](http://docs.telerik.com/kendo-ui/intro/widget-basics/create-custom-kendo-widget).

The widget targets all web browsers and mobile devices supported by jQuery and Kendo UI (latest versions).

Code should lint with ESLint as we will switch from JSHINT + JSCS.

Check our [coding guidelines about asserts, comments and logs](https://github.com/kidoju/Kidoju-Widgets/wiki/Contributing-Guidelines).

VERY IMPORTANT: We have a specific technical requirements that the widget should support being embedded in a scaled div (See CSS 2D Transforms), so mouse coordinates should be converted into a scaled drawing surface coordinates. 

## Functional requirements

### Drawing surface and toolbar

The vector drawing widget is actually two widgets:
- a drawing surface which can be embedded in a scaled div,
- a drawing toolbar which can be located anywhere on the page by targeting a CSS selector.

The drawing surface receives mouse/touch events and displays the drawing. In the following requirements:
- mousedown is actually mousedown or touchstart,
- mousemove is actually mousemove or touchmove,
- mouseup is actually is mouseup or touchup,
considering the widgets does not support multitouch (only single touch).

The toolbar comprises the following tools:

- Selection tool
- Path modification tool
- Pen tool
- Line tool
- Shape tool
- Image tool
- Stroke (Border) color tool
- Stroke (Border) width tool
- Stroke ()
- Fill color tool
- Opacity tool
- Text size tool
- Text font tool

### Selection tool


### Path modification tool


The pen tool is for free drawing.

When the pen tool is selected in the toolbar
Mouse down starts a path (move To)
Mouse move continues the path (lineto)
mouse up ends the path.

Path is drawn with current format configuration options for stroke and fill.

A message box asks "close the path?" Or better solution

Paths are simplified and smoothed on mouse up. If algorithms are idempotent maybe this can be done one mouse move.

After drawing, pen path is selected.



In selection handles should be displayed 

Grid?

Line tool

The line tool is for drawing shapes made of straight lines.

When the line tool is selected in the toolbar:
mousedown starts a line (move to)
Mousemouse does nothing,
Mouseup does nothing,
Mousedown after 300ms (click) or more than 10px away starts a new line (line to)
Mousedown within 300ms (double click) and within 10px ends the path.

Path is drawn with current format configuration options for stroke and fill.

A message box asks "close the path?" (Or maybe there is a better solution - TBC)

After drawing line path is selected.

When the selection tool is selected in the toolbar:
mousedown draws handles


When the skew tool is selected. ...


Shape tool

The shape tool is for adding shapes.

The shape tool displays a pop up with a list of shapes. Clicking one of these shapes adds it to the drawing surface.

Rectangle

Circle

Other shapes


Image tool

The image tool is for embedding images.



Text tool



Formatting tools

Fill colour

Opacity

Stroke colour




Grid and snapping


Enable/disable



Multiple components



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