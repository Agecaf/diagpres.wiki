Here's the essential knowledge on [Inkscape](https://inkscape.org/) necessary for making diagrams with diagpres.

## Getting Inkscape

You can obtain Inkscape from its [homepage](https://inkscape.org/).

## Basic Tools

On your toolbar you should be able to see several tools. The most important ones are *Select and Transform Objects* and *Draw Bezier Curves and Straight Lines*. You might also need to use *Create Rectangles and Squares*, *Create Circles, Ellipses and Arcs*, *Create and edit text objects*, *Create Stars and polygons* and *Draw freehand lines*.

Somewhere you should have some colors. Click to change the color of the fill of the selected object, Shift+Click to change the color of the stroke. This can also be done in *Object > Fill and Stroke*, where you also have more options, such as changing the width of strokes, or adding an arrow head to a line.

There are snapping options, which can be useful or can get in the way. There is a control bar (the one with a lot of points and lines) where you can enable, disable or adjust the snapping.

### Select and Transform Objects

Click an object to Select it and be able to translate it or resize it. Click again to be able to rotate it.

While transforming an object, pressing Shift, Ctrl or Alt usually changes the behaviour. For example, while translating, Ctrl fixes the horizontal or vertical position; while scaling Ctrl preserves proportions; while rotating Ctrl only allows important rotations such as 45º or 30º.

Shift+Click to select multiple objects.

You should also get a toolbar with a few useful options; *Flip selected object horizontally/vertically*, and *Lower/Raise Selection*. The latter allows changing the order in which things are.

### Draw Bézier Curves and Straight lines

Use this tool to draw lines. Use clicks without dragging to draw the lines, and right-click to finish a
path of straight lines. Ctrl to fix the slope of the line to important angles.

## Object Properties
Open this menu with *Object > Object Properties*. When you select an object, this menu will show its ID.

This is the id which we use for finding the element in order to apply filters to it during the presentation.

You can change the id of an object by changing the text in the ID field and then **clicking Set**. If you do not click Set and select a different object, the ID will not have been changed.


## Other menus

*Object > Fill and Stroke* allows you to change the an object's colors, stroke width and type, and so on.

Other menus that you might find useful are the *Object > Align and Distribute* and *Layer > Layers*.

## LaTeX

There is a very useful extension of Inkscape that allows us to use LaTeX for our diagrams. If you have it installed it will be in *Extensions > Render > Latex...*

If you do not find it, check [here](http://wiki.inkscape.org/wiki/index.php/LaTeX).

If you use it a lot, I recommend setting up a keyboard shortcut with *Edit > Preferences > Interface > Keyboard Shortcuts*.

To use it, simple write down the latex formula you want, such as `$x^2- x_0$`, in the LaTeX input field.

## Finishing up a file

When saving a file, the default Inkscape SVG format is good enough.

You might want to resize the file to the size of your diagram (since otherwise you might have too much empty space). To do so, go into *File > Document Properties > Page > Page Size*. There's a *Resize page to content* option which is particularly useful.