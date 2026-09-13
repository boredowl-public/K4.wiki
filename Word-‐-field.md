# field

Declare a private data cell that is stored independently in every subsequently constructed instance of a user-defined class.

### Syntax

~~~forth
class-name.member-name field
~~~

### Stack Notation

`( -- )`

### Example

~~~forth
: counter class 0 _.ticks ! ;
counter.ticks field

: counter.tick _.ticks @ 1 + _.ticks ! ;
: counter.count _.ticks @ ;

counter first
counter second
first.tick
first.count .       (* 1 *)
second.count .      (* 0 *)
~~~

Each field is initially zero. A field is private: it can be selected only as `_.member-name` from that class's constructor or methods. Selecting a field pushes its address, which can be used with `@` and `!`.

The declaration must be entered at interpreter level after the class has been defined. It leaves no address on the stack. Adding a field later allocates storage only in instances constructed afterward; older instances report an error if code asks them for that field.

### See also

[Classes in K4](https://github.com/boredowl-public/K4/wiki/K4-Classes), [`class`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-class), [`parameter`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-parameter), [`variable`](https://github.com/boredowl-public/K4/wiki/Word---variable)
