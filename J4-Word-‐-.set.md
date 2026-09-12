# .set

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [Variables, Constants and Parameters](https://github.com/boredowl-public/K4/wiki/Variables-and-Constants)

Replace the value held by a parameter instance.

## Stack effect

~~~text
<value> <parameter>.set ( value -- )
~~~

## Example

~~~forth
200 parameter xpos

250 xpos.set
xpos .
~~~

The value may be any J4 object and need not have the same type as the previous value. A class parameter is set through an instance, for example `99 first.size.set`; the class name itself is not a parameter instance.
