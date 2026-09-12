# parameter

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [Variables, Constants and Parameters](https://github.com/boredowl-public/K4/wiki/Variables-and-Constants)

Create a named parameter. Executing the parameter's name pushes its current value directly. Every parameter also has a `.set` method that replaces that value.

## Stack effect

~~~text
<initial-value> parameter <name> ( value -- )
<name>                         ( -- value )
~~~

## Example

~~~forth
100 parameter speed
speed .
125 speed.set
speed .
~~~

A parameter may hold any J4 object and may change type when set. The declaration itself cannot execute inside a compiled word, but an existing parameter can be read or changed there.

A qualified declaration such as `10 parameter Model.size` creates a public, per-instance parameter on a [J4 class](https://github.com/boredowl-public/K4/wiki/J4-Objects).
