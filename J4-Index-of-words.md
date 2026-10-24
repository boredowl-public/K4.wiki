**J4 Index of words** | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

# J4 Index of words

This index documents the words installed by the current J4 implementation used by KAT. Stack effects are shown on each word page.

## Packed structs and reception

See [J4 structs](J4-Structs) for layouts, local members and worked examples.

| Word | Stack effect |
| --- | --- |
| [`struct`](J4-Word---struct) | `( definition-string -- ) struct ClassName` |
| [`struct-from`](J4-Word---struct-from) | `( constructor-string -- )` |
| [`payload>struct`](J4-Word---payload-to-struct) | `( struct -- )` |
| [`payload>string`](J4-Word---payload-to-string) | `( -- string )` |
| [`signal-bind`](J4-Word---signal-bind) | `( signum receiver -- )` |
| [`signal-unbind`](J4-Word---signal-unbind) | `( signum -- )` |

## Object member syntax

| Syntax | Function |
| --- | --- |
| [`$.<selector>`](https://github.com/boredowl-public/K4/wiki/J4-Objects#members-through-stack-references) | Consume a class or instance reference and access its named member, with existing privacy rules. Works in interpreted and compiled code. |

`$.<selector>` is interpreter/compiler syntax rather than an installed dictionary word.

## ZeroMQ publishing

See [J4 ZeroMQ](J4-ZeroMQ) for support limits and J4 publisher/Python subscriber examples.

| Word | Function |
| --- | --- |
| [publisher](J4-ZeroMQ#publisher) | `( endpoint -- )` Instantiate the built-in publisher class as a named PUB socket; multiple instances are supported. |
| [.send](J4-ZeroMQ#send) | `( topic value -- )` Send topic and value as two UTF-8 frames. |
| [.close](J4-ZeroMQ#close) | `( -- )` Close the publisher. |
| [.reopen](J4-ZeroMQ#reopen) | `( -- )` Rebind the original endpoint. |

## Core

| Word | Function |
| --- | --- |
| [(\*](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-%28%2A%29) | Begin a comment block. |
| [\*)](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-%2A%29) | End a comment block begun by `(*`. |
| [words](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-words) | List the words currently installed in the J4 dictionary. |
| [debugw](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-debugw) | Display diagnostic information for a named word. |
| [forget](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-forget) | Remove a named word from the dictionary. |
| [clear](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-clear) | Remove every value from the data stack. |

## Arithmetic and mathematics

| Word | Function |
| --- | --- |
| [+](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90--) | Add two numbers. |
| [-](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-%E2%80%90) | Subtract the top number from the preceding number. |
| [*](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-*) | Multiply two numbers. |
| [/](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90--) | Divide the preceding number by the top number. |
| [>](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-greater%E2%80%90than) | Test whether the preceding number is greater than the top number. |
| [<](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-less%E2%80%90than) | Test whether the preceding number is less than the top number. |
| [=](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-equals) | Test whether two numbers are equal. |
| [pi](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-pi) | Push the mathematical constant pi. |
| [e](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-e) | Push Euler's number. |
| [sin](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-sin) | Calculate the sine of an angle in radians. |
| [cos](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-cos) | Calculate the cosine of an angle in radians. |
| [tan](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-tan) | Calculate the tangent of an angle in radians. |
| [asin](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-asin) | Calculate inverse sine, returning radians. |
| [acos](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-acos) | Calculate inverse cosine, returning radians. |
| [atan](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-atan) | Calculate inverse tangent, returning radians. |
| [atan2](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-atan2) | Calculate the angle of a y,x vector in radians. |
| [sinh](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-sinh) | Calculate the hyperbolic sine. |
| [cosh](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-cosh) | Calculate the hyperbolic cosine. |
| [tanh](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-tanh) | Calculate the hyperbolic tangent. |
| [exp](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-exp) | Raise e to the supplied power. |
| [ln](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-ln) | Calculate the natural logarithm. |
| [log](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-log) | Calculate the base-10 logarithm. |
| [log2](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-log2) | Calculate the base-2 logarithm. |
| [sqrt](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-sqrt) | Calculate a square root. |
| [cbrt](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-cbrt) | Calculate a cube root. |
| [pow](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-pow) | Raise a base to an exponent. |
| [sqr](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-sqr) | Square a number. |
| [hypot](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-hypot) | Calculate the hypotenuse from x and y. |
| [abs](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-abs) | Return the absolute value. |
| [negate](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-negate) | Change the sign of a number. |
| [floor](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-floor) | Round downward to an integral value. |
| [ceil](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-ceil) | Round upward to an integral value. |
| [round](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-round) | Round to the nearest integral value. |
| [trunc](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-trunc) | Discard the fractional part toward zero. |
| [min](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-min) | Return the smaller number. |
| [max](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-max) | Return the larger number. |
| [sign](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-sign) | Return -1, 0, or 1 according to a number's sign. |
| [mod](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-mod) | Return the floating-point remainder. |
| [radians](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-radians) | Convert degrees to radians. |
| [degrees](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-degrees) | Convert radians to degrees. |
| [deg2rad](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-deg2rad) | Convert degrees to radians; an alias-style convenience word. |
| [rad2deg](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-rad2deg) | Convert radians to degrees; an alias-style convenience word. |
| [nan?](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-nan%3F) | Test whether a number is NaN. |
| [infinite?](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-infinite%3F) | Test whether a number is infinite. |
| [finite?](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-finite%3F) | Test whether a number is finite. |

## Stack and console

| Word | Function |
| --- | --- |
| [.](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-.) | Remove and print the top object. Records are printed as CSV. |
| [.x](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-.x) | Remove and print the top numeric value in hexadecimal. |
| [.?](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-.%3F) | Remove and print a Boolean as true or false. |
| [dup](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-dup) | Duplicate the top stack object. |
| [swap](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-swap) | Exchange the top two stack objects. |
| [drop](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-drop) | Remove the top stack object. |
| [stack](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-stack) | Display the current data stack without changing it. |
| [emit](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-emit) | Print the character represented by a numeric value. |
| [."](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-.%22) | Read a string literal and push it as a J4 String. |
| [$>](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-$-) | Push the current string-buffer contents as a String object. |

## Boolean logic

| Word | Function |
| --- | --- |
| [true](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-true) | Push Boolean true. |
| [false](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-false) | Push Boolean false. |
| [and](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-and) | Calculate Boolean AND. |
| [or](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-or) | Calculate Boolean OR. |
| [xor](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-xor) | Calculate Boolean exclusive OR. |
| [not](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-not) | Negate a Boolean. |

## Definitions and storage

| Word | Function |
| --- | --- |
| [:](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-:) | Begin compiling a named J4 word. |
| [;](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-;) | Finish the current compiled definition. |
| [create](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-create) | Mark where a defining word creates and names a new word. |
| [does>](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-does-) | Begin the runtime behaviour of words produced by create. |
| [variable](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-variable) | Create a named variable whose execution pushes its variable reference. |
| [constant](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-constant) | Bind the top object to a name; executing the name pushes that object. |
| [parameter](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-parameter) | Define a mutable value that is read directly and changed with its `.set` method. |
| [.set](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-.set) | Replace a parameter instance's value. |
| [class](https://github.com/boredowl-public/K4/wiki/J4-Objects#defining-a-class) | Mark the enclosing named colon definition as a class and constructor. |
| [field](https://github.com/boredowl-public/K4/wiki/J4-Objects) | Declare a private per-instance class field with `Class.member field`. |
| [persistent](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-persistent) | Create a variable whose value can be restored from the OptionsStore. |
| [persis