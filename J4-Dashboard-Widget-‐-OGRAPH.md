# OGRAPH dashboard widget

[← Dashboard widgets](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

OGRAPH plots numeric samples against arrival time in a scrolling window. It supports up to seven named traces, drawn in green, blue, red, yellow, magenta, cyan, and white.

## Description string

~~~text
Name:OGRAPH(min=minimum,max=maximum,time=seconds,update=redraws)
Name[trace1,trace2,...]:OGRAPH(...)
~~~

## Parameters

| Parameter | Default | Effect |
| --- | --- | --- |
| **min** | 0 | Lower vertical-axis value. |
| **max** | 100 | Upper vertical-axis value; the plot is not drawn when max is not greater than min. |
| **time** | 10 | Time-window width in seconds, range 1–3600. |
| **update** | 100 | Redraws across one complete time window, range 1–10,000. |

A simple name receives numeric samples directly. A multi-trace name creates words such as **Shaft.rpm** and **Shaft.temperature**. The auxiliary word **Name-run** consumes a Boolean: false freezes the time axis and rejects new samples; true resumes both.

## Example

~~~forth
0 1 2 1 ." #Shaft[rpm,temp]:OGRAPH(min=0,max=500,time=60)" widget
125 Shaft.rpm
80 Shaft.temp
false Shaft-run
~~~