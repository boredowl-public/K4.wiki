# BUTTON dashboard widget

[← Dashboard widgets](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

BUTTON creates either a momentary push button or a two-state slide switch. A user action invokes the J4 word named by **word** and puts a numeric state on the stack: **1** for a button press or enabled slide switch, and **0** when a slide switch is disabled.

## Description string

~~~text
Name:BUTTON(type=button|slide,color=red|green|blue|grey,word=WordName,text=Caption)
~~~

## Parameters

| Parameter | Default | Effect |
| --- | --- | --- |
| **type** | button | **button** creates a momentary push button; **slide** creates a persistent on/off switch. |
| **color** | grey | Background/selected color: red, green, blue, or grey. |
| **word** | required | J4 word invoked when the control changes. |
| **text** | widget name | Visible caption. |

The widget name also becomes a J4 word. Sending a numeric value to it changes a slide switch's displayed state: zero is off and non-zero is on. It has no visible-state effect on a momentary button.

## Example

~~~forth
: StartButton 0x204 true signal ;
0 0 ." Start:BUTTON(type=slide,color=green,word=StartButton,text=Run)" widget
1 Start
~~~