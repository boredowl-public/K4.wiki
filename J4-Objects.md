# J4 Objects

[J4 structs: packed payloads, methods and automatic reception](J4-Structs).

[← J4 Language Reference](https://github.com/boredowl-public/K4/wiki/J4-Language-Reference) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

J4 classes group behaviour and storage. A class can create named instances, provide methods, share static members, and give every instance its own parameters and private fields.

## Defining a class

Put `class` inside a named colon definition:

~~~forth
: Point class
  _.y.set
  _.x.set
  7 _.hidden !
;
~~~

The class body is its constructor. It runs whenever the class creates an instance. Constructor arguments remain on the data stack and are consumed normally.

## Declaring members

Members are declared with a qualified `Class.member` name.

~~~forth
0 parameter Point.x
0 parameter Point.y
Point.hidden field
Point.count variable
42 constant Point.answer
~~~

| Declaration | Visibility | Storage |
| --- | --- | --- |
| `Class.member variable` | Public | Static: shared by the class and all instances |
| `value constant Class.member` | Available inside class methods | Static: one shared value |
| `value parameter Class.member` | Public getter and `.set` method | Instance: independent value for every instance |
| `Class.member field` | Private to methods running on that instance | Instance: independent variable storage |

Declare all instance members before creating instances. Members added later are available only to instances created afterward.

## Defining methods

Define a method with a qualified name:

~~~forth
: Point.secret _.hidden @ ;
: Point.move-y _.y.set ;
~~~

Inside a constructor or method, `_` means the current receiver. Use `_.member` to access its parameters, fields and methods. A private field cannot be addressed from outside the instance, even by using another instance name inside a method.

## Creating and using instances

Execute the class followed by a new instance name. The constructor runs immediately.

~~~forth
10 20 Point p1
30 40 Point p2

p1.x .
p1.y .
99 p1.x.set
p1.secret .
~~~

Executing an instance name by itself pushes an object reference. Public methods and members are selected with dot notation, such as `p1.x`, `p1.x.set` and `p1.secret`.

Each instance has independent instance storage, while static variables are shared:

~~~forth
1 Point.count !
p1.count @ .
p2.count @ .
~~~

## Members through stack references

Use `$.<selector>` when a class or instance reference is already on top of the data stack. The selector is written directly in the token, for example `$.secret`, `$.x` or `$.x.set`; it is not a string taken from the stack.

~~~text
( arguments... receiver -- results... )
~~~

The selector consumes the receiver. Any method arguments go below it, and the selected member determines the results. Use `dup` before a selector when you want to retain the reference.

Using the `Point` class and instances defined above:

~~~forth
p1 $.secret .             (* calls p1.secret and prints 7 *)
p1 $.x .                  (* reads p1's public x parameter *)
25 p1 $.x.set             (* sets p1's x parameter to 25 *)
p1 dup $.x . drop         (* retains p1 while reading x *)
1 p1 $.count !            (* selects the shared variable cell and stores 1 *)
p2 $.count @ .            (* prints 1 *)
~~~

| Selected member | Behaviour |
| --- | --- |
| Method | Executes with the popped reference as its receiver |
| Parameter | Pushes its current value |
| Parameter's `.set` | Consumes a value and updates that parameter |
| Variable or accessible field | Pushes its storage reference for `@` or `!` |
| Accessible constant | Pushes its value |

Nested selectors such as `$.x.set` use the same member path resolution as `p1.x.set`. A class reference can select static members and methods, but cannot provide per-instance storage.

### Interpreted and compiled selectors

The syntax works both at the interpreter and inside compiled definitions. Compiled selectors resolve the receiver and member at execution time, so a single word can operate on different instances:

~~~forth
: read-x $.x ;
p1 read-x .               (* prints 25 *)
p2 read-x .               (* prints 30 *)
~~~

Calling a normal user-defined instance by name pushes its reference. Classes with custom invocation behaviour, such as parameters, may instead push a value.

### Privacy rules

Stack selectors preserve the privacy rules of named member access:

- Interpreted selectors and selectors compiled in ordinary global words have public access only.
- A selector compiled in a class constructor or method has that enclosing class's access rights. It may read the class's private constants.
- A private instance field is accessible only when the reference is the current receiver and the selector belongs to that class's constructor or method. Even a method of the same class cannot access another instance's private fields.
- Calling a global helper from a class method does not grant that helper private access.

For example:

~~~forth
: Point.read-hidden $.hidden @ ;
p1 p1.read-hidden .       (* allowed: the stack reference is the current receiver *)
p2 p1.read-hidden         (* error: p2 is not the current receiver *)
p1 $.hidden              (* error: interpreted access to a private field *)

: outside-read $.hidden @ ;
: Point.via-helper outside-read ;
p1 p1.via-helper          (* error: outside-read has no class access rights *)
~~~

Member resolution checks privacy before entering the selected method, and restores the previous receiver after a method returns or fails.

### Invalid selectors

An empty stack, a value that is not a class or instance reference, an unknown member, or inaccessible instance storage causes an error. `$.`, a trailing dot, and empty path segments such as `$.x..set` are invalid. Stack selectors cannot be used as definition names or quoted as existing dictionary words. The selector spelling inside a string remains ordinary text.

## Complete example

~~~forth
: Counter class
  _.value.set
;

0 parameter Counter.value
Counter.instances variable

: Counter.increment
  _.value 1 + _.value.set
;

10 Counter first
20 Counter second
first.increment
first.value .
second.value .
~~~
