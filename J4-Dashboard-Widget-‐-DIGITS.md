# DIGITS dashboard widget

[← Dashboard widgets](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

DIGITS displays a numeric J4 value on a seven-segment display. Leading zeroes are suppressed, while zero itself is displayed as 0 or with the requested decimal places.

## Description string

~~~text
Name:DIGITS(n=digits,dec=decimal-places,units=text)
~~~

## Parameters

| Parameter | Default | Effect |
| --- | --- | --- |
| **n** | 4 | Display positions; accepted range 0–10. A negative value also needs a position for its minus sign. |
| **dec** | no decimal point | Digits after the decimal point; accepted range 0–10 when supplied. |
| **units** | empty | Text displayed beside the digits. |

The widget name becomes a J4 word accepting one numeric value. Non-finite values and values that cannot fit are shown as minus signs across the display.

## Example

~~~forth
0 0 ." RPM:DIGITS(n=5,dec=0,units=RPM)" widget
125 RPM
~~~