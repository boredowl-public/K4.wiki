# J4 dashboard widgets

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

J4 creates KAT dashboard widgets with the **widget** word. A dashboard must first be created or selected with **dashboard**.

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
| [DIGITS](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-DIGITS) | A fixed-width seven-segment numeric display. |
| [GAUGE](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-GAUGE) | A bounded analogue gauge for a single numeric value. |
| [LABEL](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-LABEL) | A read-only, full-width text box for displaying formatted J4 values. |
| [OGRAPH](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-OGRAPH) | A scrolling time-axis oscillograph with up to seven traces. |
| [PLOT2D](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-PLOT2D) | An x-y plot with up to seven traces and optional connecting lines. |

## Complete example

~~~forth
2 2 ." Laboratory" dashboard
0 0 ." RPM:DIGITS(n=5,dec=0)" widget
1 0 ." Speed:GAUGE(units=RPM,min=0,max=500)" widget
0 1 2 1 ." #Shaft:OGRAPH(min=0,max=500,time=60)" widget
render
~~~