Vector drawing

Technical requirements

JQuery and Kendo UI professional only. No third party library.
Targets web and mobile.
Test (jscs and jshint)
Important: scale
Multilingual
Log
Assert
Typescript.
Comments.
Pull requests.

The general architecture of an mvvm kendo ui widget is:
On mouse down and mouse mouse, draw on screen,
On mouse up, persist to bound observable which should trigger the refresh method.

Value or source binding.

Functional requirements

Describe surface and toolbar

Mousedown is mousedown or touch start,
Mouse move is mousedown or touch
Mouse up is mousedown or

Pen tool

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