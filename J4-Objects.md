# J4 Objects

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
