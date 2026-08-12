# GAUGE dashboard widget

[← Dashboard widgets](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

GAUGE displays one numeric value on an analogue dial. Incoming values are clipped to the configured range.

## Description string

~~~text
Name:GAUGE(min=minimum,max=maximum,units=text,title=text)
~~~

## Parameters

| Parameter | Default | Effect |
| --- | --- | --- |
| **min** | 0 | Lower scale limit; accepted range -1,000,000 to 1,000,000. |
| **max** | 100 | Upper scale limit; accepted range -1,000,000 to 1,000,000. |
| **units** | empty | Unit text displayed on the dial. |
| **title** | widget name | Heading above the gauge; an empty title suppresses it. |

The widget name becomes a J4 word accepting one numeric value.

## Example

~~~forth
1 0 ." Speed:GAUGE(units=RPM,title=Turbine,min=0,max=500)" widget
275 Speed
~~~