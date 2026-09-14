# parameter

Create a named value with independent storage and a public `.set` selector. `parameter` is K4's built-in native class and also supplies the per-instance parameter member type for user-defined classes.

### Creating a parameter word

~~~forth
initial-value parameter name
~~~

Stack effect: `( initial-value -- )`

~~~forth
10 parameter amount
amount .            (* 10 *)
25 amount.set
amount .            (* 25 *)

: increase amount 1 + amount.set ;
increase
~~~

Executing `amount` pushes its stored value. Executing `amount.set` consumes and stores a replacement value. The declaration consumes the following token as the name and leaves no address on the stack.

### Declaring a class parameter

~~~forth
initial-value parameter class-name.member-name
~~~

~~~forth
: scale class _.factor.set ;
0 parameter scale.factor

5 scale fivefold
7 scale sevenfold

fivefold.factor .       (* 5 *)
sevenfold.factor .      (* 7 *)
9 fivefold.factor.set
~~~

Every instance receives an independent copy of the declared initial value. A class parameter is public: `instance.member-name` reads it and `value instance.member-name.set` changes it. Inside a constructor or method, use `_.member-name` and `_.member-name.set`.

Parameter values are native K4 cells. If a cell contains an address, the address is copied; the pointed-to data is not duplicated or managed. Adding a parameter after instances exist gives storage only to instances constructed afterward.

Parameters obey normal vocabulary qualification. Creation must occur at interpreter level, and the new base name must be unqualified and unused in the current vocabulary.

### See also

[Classes in K4](https://github.com/boredowl-public/K4/wiki/K4-Classes), [`class`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-class), [`field`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-field), [`variable`](https://github.com/boredowl-public/K4/wiki/Word---variable), [`constant`](https://github.com/boredowl-public/K4/wiki/Word---constant)
