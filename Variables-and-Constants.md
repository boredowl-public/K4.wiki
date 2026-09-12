# Variables, Constants and Parameters

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

J4 provides three common forms of named storage: variables, constants and parameters.

## Variables

A variable holds a value in mutable storage. Executing its name pushes the variable reference, so use `@` (or `fetch`) to read it and `!` (or `store`) to replace it.

~~~forth
variable count
10 count !
count @ .
~~~

## Constants

A constant binds a value to a name. Executing the name pushes the value directly.

~~~forth
42 constant answer
answer .
~~~

## Parameters

A parameter is mutable like a variable, but reads like a constant. Its name pushes its current value directly; no `@` is required. Replace the value with the automatically provided `.set` method.

~~~forth
200 parameter xpos
xpos .
250 xpos.set
xpos .
~~~

Parameters may hold any J4 object and may change type when set. A parameter declaration is a defining operation and cannot execute from inside a compiled word, although compiled words may read and set an existing parameter.

Parameters can also be declared as public instance members of a [J4 class](https://github.com/boredowl-public/K4/wiki/J4-Objects):

~~~forth
: Model class ;
10 parameter Model.size
Model first
Model second
99 first.size.set
first.size .
second.size .
~~~

Each instance receives independent parameter storage.

## Comparison

| Kind | Declaration | Reading | Updating | Class-member behaviour |
| --- | --- | --- | --- | --- |
| Variable | `variable count` | `count @` | `value count !` | Public and static when declared as `Class.member variable` |
| Constant | `value constant name` | `name` | Cannot be changed | Static when declared as `value constant Class.member` |
| Parameter | `value parameter name` | `name` | `value name.set` | Public and per-instance when declared as `value parameter Class.member` |

See [parameter](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-parameter) and [.set](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-.set) for their word references.
