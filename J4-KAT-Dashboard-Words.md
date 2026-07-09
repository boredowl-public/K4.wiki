# KAT Dashboards

## Creation

To create a new dashboard, use the expression:    

`<rows> <cols> <string:name> dashboard`   

This expression creates a dashboard window using the title given by the string name. This window is divided into equally size rows and columns as specified by the <rows> and <cols> values. For example the expression:

`2 2 ." Lamp" dashboard`

Creates a window like:     

<img width="300" height="328" alt="image" src="https://github.com/user-attachments/assets/53b6c0ac-374d-4b19-81ed-13fa60f512e2" />

See that the window has the title "Dashboard: lamp" with two rows and two columns. When cells are created, they are labelled with the row column address so you can easily navigate them when you add widgets.  

KAT allows you to make as many dashboards as you need, they just have to have unique names.

##  Widgets

A widget is an object that is drawn into a dashboard cell. This object displays data in some form. Every time you create a widget it is given a name and that name becomes a word in the J4 dictionary.

J4 has a catalog of widgets that you can choose from:    

* DIGITS - "SevenSegment" style display with arbitrary digits and moveable decimal place
* GAUGE - A "Gauge" style display (like a car speedometer) with variable scale
* OGRAPH - An "Oscillograph" that displays a trace joining points in time as they arrive. Variable scale and time frame. The time window varies from now to a specified number of seconds in the past. Up to seven traces in different colours on one scale.
* PLOT2D - The "Plot2D" Widget plots a dependent variable against an independent one. Up to seven separate plots on one scale with variable x and y scale ranges. It can display a point cloud or points joined by lines

