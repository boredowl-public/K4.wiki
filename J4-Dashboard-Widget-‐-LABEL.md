# LABEL dashboard widget

[← Dashboard widgets](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

LABEL displays a J4 object's printable string in a read-only text box that fills the width of its enclosing dashboard control. The widget name becomes a J4 word; executing `value Name` updates the displayed text.

## Description string

~~~text
Name:LABEL(Size=size,Align=alignment,Prefix=text,Suffix=text,Width=characters,Decimals=places)
~~~

## Parameters

| Parameter | Default | Effect |
| --- | --- | --- |
| **Size** | Small | Font size: `Small` is 10 point, `Medium` is 16 point, and `Large` is 24 point. |
| **Align** | Left | Horizontal alignment: `Left`, `Right`, or `Centre`. `Center` is also accepted. |
| **Prefix** | empty | Text placed before the displayed value. Each underscore (`_`) in this property is displayed as a space. |
| **Suffix** | empty | Text placed after the displayed value. Each underscore (`_`) in this property is displayed as a space. |
| **Width** | natural | For Strings, limits the value to this many Unicode characters by truncating excess characters. Shorter Strings are not padded. For numbers, defines a right-aligned field padded with leading spaces; an overflowing number is replaced by `*` characters filling the field. Prefix and suffix are outside this width. |
| **Decimals** | natural | For numbers, displays exactly this many decimal places. Zero displays an integer. When omitted, numbers use their natural representation. |

Property names are matched without regard to case. Prefix and suffix substitution applies only to those properties; underscores in the assigned J4 value remain unchanged.

## Examples

A centred record count with text on both sides:

~~~forth
0 0 ." Record:LABEL(Size=Medium,Align=Centre,Prefix=Record:_,Suffix=_records)" widget
10 Record
~~~

This displays:

~~~text
Record: 10 records
~~~

A fixed-width numeric display:

~~~forth
0 0 ." Reading:LABEL(Width=8,Decimals=3)" widget
12.5 Reading
~~~

The numeric value is displayed as `  12.500`. A value too large for the eight-character field is displayed as `********`.

A String is truncated to the requested width:

~~~forth
0 0 ." Status:LABEL(Width=5,Prefix=[,Suffix=])" widget
." Running" Status
~~~

This displays `[Runni]`.
