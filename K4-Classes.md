# Classes in K4

K4 classes group data and methods behind a class word. Each instance is itself a K4 word, so an instance can be named, looked up, placed in a vocabulary, passed by reference, and used with ordinary compiled K4 code.

Classes are deliberately small and dictionary-based. A class and all of its instances share the same method definitions and class-level members. Every instance has separate storage for its fields and parameters.

## A complete example

~~~forth
: counter class _.start.set 0 _.ticks ! ;

0 parameter counter.start
counter.ticks field
counter.total variable
2 constant counter.step

: counter.tick
    _.start _.step + _.start.set
    _.ticks @ 1 + _.ticks !
;

: counter.count _.ticks @ ;
: counter.total@ _.total @ ;

10 counter first
20 counter second

first.tick
first.start .       (* 12 *)
first.count .       (* 1 *)
second.start .      (* 20: independent instance storage *)

123 counter.total !
first.total@ .      (* 123: shared class storage *)
second.total@ .     (* 123 *)
~~~

This example defines a class named `counter`, declares four kinds of member, defines three methods, and constructs two instances. The constructor receives the value already on the stack and runs with the new instance as its current receiver.

## Defining a class

A user class is a named colon definition whose first word is `class`:

~~~forth
: class-name class constructor-body ;
~~~

`class` must be the first word after the class name. The rest of the definition is the constructor. A class may have an empty constructor:

~~~forth
: marker class ;
~~~

The constructor runs whenever an instance is made. Within it, `_.member` selects a member of the new instance. Members and methods may be referenced before they are declared, provided they exist by the time that code executes.

Class definitions do not support inheritance. K4 also provides no automatic instance deletion; class metadata and instance storage occupy the normal K4 dictionary arena.

## Declaring members

Declare members at interpreter level after defining the class. A declaration is qualified with the class name.

| Declaration | Storage | Visibility and behavior |
| --- | --- | --- |
| `class-name.shared variable` | One shared cell, initially zero | Public. Selecting it pushes its address for `@` or `!`. |
| `class-name.scratch field` | One independent cell in each instance, initially zero | Private. Inside the class, selecting it pushes its address for `@` or `!`. |
| `value constant class-name.factor` | One shared value | Private and read-only. Inside the class, selecting it pushes the value. |
| `value parameter class-name.amount` | One independent value in each instance | Public. Selecting it reads the value; `.set` writes it. |

For example:

~~~forth
: scale class _.factor.set ;

0 parameter scale.factor
scale.calls field
scale.enabled variable
10 constant scale.limit
~~~

These qualified declarations leave nothing on the stack. This differs from an ordinary unqualified declaration such as `variable name`, whose existing K4 behavior is unchanged.

The initial values of constants and parameters are copied as native K4 cells. A cell may contain an integer, Boolean, floating-point bit pattern, or address. An address is copied as an address: K4 does not duplicate the object or string to which it points, and its normal ownership and lifetime rules still apply.

A data-member name cannot be redeclared or replaced. A member name also cannot duplicate a method name.

## Defining methods

Define a public method with a class-qualified colon definition:

~~~forth
: scale.apply _.factor * ;
: scale.reset 0 _.factor.set ;
~~~

Only a user-defined class can own a method defined this way. Methods are shared by every instance; K4 does not copy a method body into each instance.

Inside a constructor or method, use `_.name` to select a member of the current receiver:

~~~forth
_.factor              (* read a parameter *)
25 _.factor.set       (* write a parameter *)
_.calls @             (* read a private field *)
1 _.calls !           (* write a private field *)
_.limit               (* read a private constant *)
_.enabled @           (* read a public static variable *)
_.reset               (* call another method on the same receiver *)
~~~

Self calls can be nested or recursive. The current receiver is restored after nested calls and after errors. An interrupt does not inherit the foreground method receiver.

Explicit object qualification does not grant private access. For example, `an-instance.calls` and `scale.limit` fail because fields and constants may only be reached through `_.member` inside that class.

## Constructing instances

Execute the class word at interpreter level and follow it with a new, unqualified instance name:

~~~forth
5 scale fivefold
7 scale sevenfold
~~~

Values needed by the constructor must already be on the stack. Construction consumes the following token as the instance name. It does not leave an instance address on the stack.

Construction is only valid at interpreter level; it cannot be placed inside a colon definition. The instance name must not already exist in the current vocabulary. To create an instance in another vocabulary, select that vocabulary first and then use an unqualified name:

~~~forth
vocab objects
setvocab objects
5 scale fivefold
setvocab _

objects::fivefold.factor .
~~~

If the constructor fails—for example because of stack underflow or an unknown member—the instance name is not published. The same name can be used in a later successful construction. Effects that the failed constructor has already made on other objects are not rolled back.

## Selecting members and calling methods

Use a dot after a class or instance name:

~~~forth
fivefold.factor          (* read a public instance parameter *)
8 fivefold.factor.set    (* write it *)
fivefold.apply           (* invoke a public method *)
scale.enabled            (* address of a public shared variable *)
fivefold.enabled         (* the same shared variable via an instance *)
~~~

Public shared variables can be selected through either the class or any instance. A class-qualified method can run when it uses only shared members. A field or parameter requires an instance because its value lives in instance storage.

Executing an ordinary user-class instance without a selector pushes that instance's word reference:

~~~forth
fivefold addr fivefold = .?
~~~

The built-in `parameter` class is a special native class: executing a parameter instance pushes its stored value instead.

## Bound method references

`addr` and `lookup` can obtain references to public methods and parameters. The resulting reference remains bound to the selected receiver:

~~~forth
addr fivefold.apply execute

." fivefold.factor.set" lookup
8 swap execute
~~~

Private fields and constants cannot be obtained this way. A reference to a method on one instance does not change receiver when it is executed elsewhere.

K4 creates selector handles on demand in the dictionary arena. Ordinary direct or compiled calls do not allocate a new handle each time.

## Forward references and later changes

A constructor or method may contain `_.name` before that member or method has been defined. Resolution occurs when necessary at execution time:

~~~forth
: walker class _.reset ;
: walker.step _.next ;
: walker.next 1 + ;
: walker.reset ;

walker one
~~~

Methods may be added or replaced after instances have been constructed. Existing instances and already compiled callers see the new method definition. Class-member declarations cannot be replaced.

Fields and parameters added later have storage only in instances constructed after the declaration. An older instance reports an error if code asks it for that newer storage.

Compiled selectors cache their resolved member slot or method. K4 invalidates those caches when the class dictionary changes or relevant dictionary space is reclaimed with `forget`, preventing a compiled call from retaining a stale pointer.

## The built-in `parameter` class

`parameter` is a native class supplied by K4. It provides one independently stored value and a `.set` method:

~~~forth
10 parameter amount
amount .
25 amount.set
amount .

: increase amount 1 + amount.set ;
increase
~~~

The declaration syntax is `initial-value parameter instance-name`. Reading or setting a parameter works in interpreted and compiled code. Parameters can be placed in vocabularies, and qualified access such as `alpha::amount.set` follows the normal K4 vocabulary rules.

## Naming rules and limitations

- Class construction must be entered at interpreter level.
- `class` must be first in an ordinary named colon definition.
- An instance name is unqualified and is created in the current vocabulary.
- An instance name cannot replace an existing word in that vocabulary.
- A user member name may contain at most 13 characters. Its stored selector includes the leading dot within K4's 14 significant identifier bytes.
- The final `.set` on a parameter is a separate selector suffix and does not reduce the parameter-name limit.
- Only parameters have a `.set` selector.
- Fields and constants are private; methods, parameters, and shared variables are public.
- There is no inheritance, automatic deletion, managed object copying, or constructor rollback.
- Classes, members, instances, compiled selectors, and bound handles all consume the bounded K4 dictionary arena.

## Common errors

| Situation | Result |
| --- | --- |
| `class` is not first in a named definition | `class must be first in an ordinary colon definition` |
| `_.member` is used outside a constructor or method | A self-reference error is reported. |
| An unknown method is called | `Unknown class method` |
| A field or constant is explicitly accessed from outside its class | A private-member error is reported. |
| `.set` is used on anything other than a parameter | `Only parameters have a set method` |
| A class is invoked inside compiled execution | `Class construction is only valid at interpreter level` |
| An instance lacks storage for a later field or parameter | `Member requires instance storage` |
| A constructor fails | The instance is not created or published. |

## Native classes for firmware extensions

Firmware can install a native class with:

~~~cpp
static PrivateDictionary dictionary = {
    methods,
    constructor,
    invoke,
    instanceCells
};

Kairos4::installClass("Pair", &dictionary);
~~~

The `PrivateDictionary` provides:

- a linked chain of public method words;
- a constructor entry point;
- the default invocation entry point used when an instance word is executed;
- the number of native cells allocated independently for each instance.

The descriptor, method words, constructor, and invocation word must outlive every instance. Define the complete native method set before constructing instances. Native methods obtain the receiver with `Kairos4::methodReceiver()` and its storage with `Kairos4::instanceData(receiver)->values`. Use `Kairos4::executeWord()` and `Kairos4::executeMethod()` when dispatching class-aware words from firmware.

For aggregate initialisation, a four-element `PrivateDictionary` initializer leaves the trailing user-class metadata zero-initialised. Native classes do not use user-declared fields, constants, parameters, or late method definitions.

## Packed structs with methods and local state

[Structs in K4](K4-Structs) use the same method and member syntax, but retain a
separate packed payload at the start of instance storage. Added fields and
parameters are excluded from `.bytes`, `.size` and `.copy!`. As with ordinary
classes, later state declarations apply only to future allocations; methods are
shared by existing instances. The struct guide includes complete signal sender
and automatic receiver examples.

Native/struct instances no longer allocate every method binding eagerly. Ordinary
calls use shared implementations; explicit executable references allocate reusable
receiver-bound handles when requested. This affects dictionary storage, not the
public calling syntax.
