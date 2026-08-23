# twidget

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Create a dashboard widget on a tab previously declared with **tabs**. The tab-name word selects the destination tab, and the widget name creates the same input and auxiliary words as **widget**.

## Stack effect

~~~text
( tab-name description -- )
~~~

## Example

~~~forth
Overview ." Shaft:OGRAPH(min=0,max=500,time=60)" twidget
~~~

See [Dashboard widgets](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets#tabbed-cells) for tab declaration and placement rules.
