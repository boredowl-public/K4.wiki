# J4 dashboard widgets

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

J4 creates KAT dashboard widgets with the **widget** word. Widgets can also be placed on named tabs with **tabs** and **twidget**. A dashboard must first be created or selected with **dashboard**.

## General description syntax

~~~text
Name:TYPE(parameter=value,parameter=value)
~~~

Property names and widget types are case-sensitive as documented. Whitespace surrounding the name, type, and properties is removed. Properties are comma-separated, may appear at most once, and unsupported properties cause widget creation to fail.

After creation, each widget name becomes a J4 word used to send data to that widget.

## Placement

A normal widget occupies one dashboard cell:

~~~forth
row column ." Name:TYPE(...)" widget
~~~

Prefix the description with **#** to supply horizontal and vertical spans:

~~~forth
row column horizontal-span vertical-span ." #Name:TYPE(...)" widget
~~~

Row and column positions are zero-based. Spans smaller than one are treated as one.

## Tabbed cells

Dashboard cells can contain several stacked layers of widgets. The layers are called tabs, and have label with the tab name. Clicking on that label brings that tab to the top and hides all others.

Use **tabs** to assign one or more named tabs to a dashboard cell. The horizontal and vertical spans follow the row and column, and the final string is a comma-separated list of tab names:

~~~forth
row column horizontal-span vertical-span ." TabName1,TabName2" tabs
~~~

Each tab name must be globally unique and must not conflict with an existing J4 word. Defining the tabs creates a J4 word for each tab name. Use that word with **twidget** to place widgets on the tab:

~~~forth
TabName1 ." Name:TYPE(...)" twidget
~~~

Multiple widgets can be assigned to the same tab. A widget with the same root name replaces the previous widget on that tab. Use **twidget**, rather than **widget**, for a cell containing tabs. Recreating a dashboard removes its previous tab-name words so the same dashboard definition can be run again.

## Multiple traces

OGRAPH and PLOT2D accept bracketed trace names:

~~~text
Root[trace1,trace2,...]:TYPE(...)
~~~

This creates J4 input words named **Root.trace1**, **Root.trace2**, and so on. Both widgets allow up to seven traces.

## Available widgets

| Type | Purpose |
| --- | --- |
| [BUTTON](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-BUTTON) | A push button or two-state slide switch that calls a named J4 word. |
| [CANVAS](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-CANVAS) | A scalable retained drawing surface for static objects and redrawable sprites. |
| [DIGITS](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-DIGITS) | A fixed-width seven-segment numeric display. |
| [GAUGE](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-GAUGE) | A bounded analogue gauge for a single numeric value. |
| [LABEL](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-LABEL) | A read-only, full-width text box for displaying formatted J4 values. |
| [OGRAPH](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-OGRAPH) | A scrolling time-axis oscillograph with up to seven traces. |
| [PLOT2D](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-PLOT2D) | An x-y plot with up to seven traces and optional connecting lines. |

## Dashboard plug-ins

Additional widget types can be installed from separate Java JARs. See [Dashboard plug-ins](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Plug-ins) for registration, updating, the Java API and links to the individual guides:

| Plug-in | Purpose |
| --- | --- |
| [2DPOLAR / RADAR](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Plugin-2DPOLAR) | Polar plots, radar sweep beams and adjustable persistence. |
| [POINTCLOUD](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Plugin-POINTCLOUD) | Rotatable and zoomable 3D point clouds. |
| [HISTOGRAM](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Plugin-HISTOGRAM) | Frequency distributions, dice-count sliders and expected-value markers. |

## Complete example

~~~forth
2 2 ." Laboratory" dashboard
0 0 ." RPM:DIGITS(n=5,dec=0)" widget
1 0 ." Speed:GAUGE(units=RPM,min=0,max=500)" widget
0 1 2 1 ." Overview,History" tabs
Overview ." Shaft:OGRAPH(min=0,max=500,time=60)" twidget
History ." Saved:LABEL(Size=Medium,Align=Centre,Prefix=Saved:_,Suffix=_records)" twidget
render
~~~
