# class

Mark a named colon definition as a user-defined class. `class` must be the first word in the definition; the remaining body becomes the constructor.

### Syntax

~~~forth
: class-name class constructor-body ;
~~~

### Stack Notation

The stack effect of the definition depends on its constructor. `class` itself has no stack effect.

### Example

~~~forth
: scale class _.factor.set ;
0 parameter scale.factor
: scale.apply _.factor * ;

5 scale fivefold
10 fivefold.apply       (* leaves 50 *)
~~~

Executing `scale` at interpreter level runs the constructor and consumes the following token, `fivefold`, as the new instance name. `_.factor.set` selects the new instance as the constructor's receiver.

`class` is compile-only. Construction is valid only at interpreter level and cannot be placed inside another colon definition.

### See also

[Classes in K4](https://github.com/boredowl-public/K4/wiki/K4-Classes), [`field`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-field), [`parameter`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-parameter), [`:`](https://github.com/boredowl-public/K4/wiki/Word---(colon))
