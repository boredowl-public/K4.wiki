# PLOT2D dashboard widget

[← Dashboard widgets](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

PLOT2D plots x-y points rather than values against time. It supports up to seven named traces, drawn in green, blue, red, yellow, magenta, cyan, and white.

## Description string

~~~text
Name:PLOT2D(xmin=value,xmax=value,ymin=value,ymax=value,points=count,lines=0|1,xlabel=text,ylabel=text)
Name[trace1,trace2,...]:PLOT2D(...)
~~~

## Parameters

| Parameter | Default | Effect |
| --- | --- | --- |
| **xmin** | 0 | Lower horizontal-axis value. |
| **xmax** | 100 | Upper horizontal-axis value. |
| **ymin** | 0 | Lower vertical-axis value. |
| **ymax** | 100 | Upper vertical-axis value. |
| **points** | 1000 | Maximum retained points per trace, range 1–100,000. |
| **lines** | 0 | 0 draws points only; 1 joins consecutive points. |
| **xlabel** | X | Horizontal-axis label. |
| **ylabel** | Y | Vertical-axis label. |

Each generated trace word consumes a two-value tuple: x followed by y. The auxiliary word **Name-clear** consumes a trace number: 0 clears every trace, while 1–7 selects an individual trace.

## Example

~~~forth
0 0 2 2 ." #Orbit[x1,x2]:PLOT2D(xmin=-10,xmax=10,ymin=-10,ymax=10,lines=1)" widget
3 4 tuple Orbit.x1
0 Orbit-clear
~~~