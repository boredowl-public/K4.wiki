# tabs

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Assign one or more named tabs to a dashboard cell. Tab names are comma-separated, globally unique, and become J4 words used by **twidget**.

## Stack effect

~~~text
( row column horizontal-span vertical-span names -- )
~~~

## Example

~~~forth
0 1 2 1 ." Overview,History" tabs
~~~

See [Dashboard widgets](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets#tabbed-cells) for placement rules and a complete example.
