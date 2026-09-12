# J4 Dashboard Widget ‐ CANVAS

[← J4 dashboard widgets](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

A CANVAS is a scalable retained drawing surface. J4 adds drawing objects in logical viewport coordinates; KAT keeps those objects and paints them whenever the widget is displayed or resized.

## Creating a canvas

~~~forth
1 1 ." Drawing" dashboard
0 0 ." view:CANVAS(vieww=600,viewh=400,scale=fit)" widget
0 400 0 300 view.viewport
~~~

`vieww` and `viewh` set the initial logical dimensions. `scale` may be:

- `fit`: preserve the aspect ratio and show the entire viewport.
- `fill`: preserve the aspect ratio and fill the widget, cropping where necessary.
- `stretch`: scale the two axes independently.

Use `.viewport` to replace the logical bounds with `xmin xmax ymin ymax`. Bounds must be finite and increasing.

## Drawing style

Style changes affect objects drawn afterward. Every retained object keeps a snapshot of its style.

| Method | Stack input | Effect |
| --- | --- | --- |
| `.pencil` | `width color` | Set outline width in screen pixels and its colour |
| `.fill` | `color` | Set the fill colour; `empty` disables filling |
| `.font` | `string` | Select a font family |
| `.font-size` | `size` | Set a positive text size |
| `.font-style` | `string` | Use any combination of `bold`, `italic`, `under` and `strike` |
| `.text-align` | `string` | Set `left`, `center` or `right` anchoring |

## Canvas objects

| Method | Stack input | Object |
| --- | --- | --- |
| `.line` | `x1 y1 x2 y2` | A line |
| `.rectangle` | `x y width height radius` | A rectangle; zero radius gives square corners |
| `.circle` | `x y radius` | A circle |
| `.text` | `string x y` | Text whose anchor lies on its top edge |

Widths, heights and radii must be non-negative. Coordinates and dimensions must be finite. A rectangle's radius is limited to half its smaller dimension.

~~~forth
3 white view.pencil
blue view.fill
20 20 100 60 8 view.rectangle
80 120 25 view.circle
." Status" 20 180 view.text
~~~

## Static objects and sprites

Objects drawn normally are **static**. Their geometry is recorded once and survives `.redraw` unchanged. Resizing or repainting the window only paints the cached geometry; it does not execute J4 again.

A **sprite** is a group of objects produced by one compiled canvas method invocation while sprite mode is active. The canvas remembers that invocation. Calling `.redraw` runs it again, replacing that sprite's cached objects with newly calculated geometry. Parameters are therefore convenient for sprite position, colour and visibility.

~~~forth
100 parameter ball-x
100 parameter ball-y

: _view.ball
  1 yellow _.pencil
  yellow _.fill
  ball-x ball-y 8 _.circle
;

sprite view.ball unsprite

120 ball-x.set
90 ball-y.set
_view.redraw
~~~

`sprite` enables sprite recording and `unsprite` returns to static drawing. Sprite drawing must originate in a compiled canvas method so there is a method invocation to replay. Multiple object calls made by that invocation form one sprite. Repeated invocations create separate sprites.

The order is retained. If sprites overlap, the most recently drawn sprite is selected first.

## Mouse position and clicks

`mouse-x @` and `mouse-y @` report the most recent pointer position in the canvas's logical coordinates.

Only sprites participate in canvas hit testing; static objects do not become click payloads. Filled interiors and visible outlines can be selected. A dashboard click handler receives a stable reference to the selected sprite, or `none` when the background is clicked. Use the `dashboard-click` signal with the normal dashboard `attach` mechanism.

## Redrawing

~~~forth
_view.redraw
~~~

`.redraw` regenerates every sprite from its recorded method invocation, preserves static objects, and requests a repaint. It replaces sprite contents rather than appending duplicates. Recursive canvas redraw is not permitted.
