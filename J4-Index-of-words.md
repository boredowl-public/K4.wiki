**J4 Index of words** | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

# J4 Index of words

This index documents the words installed by the current J4 implementation used by KAT. Stack effects are shown on each word page.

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
| [persists](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-persists) | Write registered persistent-variable values to the OptionsStore. |
| [fetch](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-fetch) | Fetch and push a variable's stored value. |
| [@](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-@) | Fetch and push a variable's stored value; alias for `fetch`. |
| [store](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-store) | Store a value in a variable. |
| [!](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-!) | Store a value in a variable; alias for `store`. |
| [!self](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-!self) | Store an object inside the enclosing compiled word. |
| [@self](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-@self) | Fetch the object stored inside the enclosing compiled word. |
| [persistself](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-persistself) | Restore and register the enclosing word's self object for persistence. |
| [createRecord](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-createRecord) | Create a mutable Record with keys declared by a comma-separated string. |
| [record](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-record) | Store a number, Boolean, or String under an existing Record key. |
| [stamp](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-stamp) | Assign the current epoch-millisecond timestamp to a Record. |
| [experiment](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-experiment) | Insert an Experiment row and report success. |
| [databaseexception](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-databaseexception) | Variable containing the last database error, or a blank String. |
| [ed-settings](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-ed%E2%80%90settings) | Select the system and run for ExperimentalData inserts. |
| [ed-row](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-ed%E2%80%90row) | Push the row number for the next ExperimentalData insert. |
| [ed-insert](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-ed%E2%80%90insert) | Insert a Record as JSON into ExperimentalData. |
| [env-settings](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-env%E2%80%90settings) | Select the system for Environment inserts. |
| [env-record](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-env%E2%80%90record) | Insert a Record as JSON into Environment. |
| [tuple](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-tuple) | Combine the current stack contents into one tuple object. |
| [detuple](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-detuple) | Push a selected tuple element. |
| [untuple](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-untuple) | Remove a tuple and push all of its elements in tuple order. |

## Frames

J4 frames follow the K4 frame model. See [J4 Frames](https://github.com/boredowl-public/K4/wiki/J4-Frames) for concepts and examples.

| Word | Function |
| --- | --- |
| [{](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-%7B) | Open a frame with arguments and locals. |
| [}](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-%7D) | Close the current frame and discard its working values. |
| [()](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-%28%29) | Fetch a frame argument by its one-based index. |
| [#ld](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-%23ld) | Fetch a frame local by its one-based index. |
| [#st](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-%23st) | Store a value in a frame local by its one-based index. |
| [->}](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-%E2%80%90%3E%7D) | Close the frame while preserving a specified number of return values. |

## Arrays

See [KAT Arrays](https://github.com/boredowl-public/K4/wiki/J4-KAT-Array-Words) for array concepts, multidimensional indexing, mutability, iteration, and complete examples.

| Word | Function |
| --- | --- |
| [array](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-array) | Define a named, fixed-size multidimensional array. |
| [dynarray](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-dynarray) | Define a named array with a growing highest dimension. |
| [append](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-append) | Append one complete slice to a dynamic array. |
| [arrayfill](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-arrayfill) | Fill every cell of a static array with independent copies. |
| [arrayclear](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-arrayclear) | Empty a dynamic array or unassign every cell of a static array. |
| [arrayfreeze](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-arrayfreeze) | Convert a dynamic array to a static array in place. |
| [.size](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-.size) | Return the current size of an array dimension. |
| ['](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-%27) | Push a word reference without executing it. |
| [apply](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-apply) | Invoke a word once for every array element. |
| [arrayput](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-arrayput) | Replace the current array element from an applied word. |

## Conditionals and loops

| Word | Function |
| --- | --- |
| [assert](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-assert) | Continue when the Boolean condition is true; terminate execution when it is false. |
| [if](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-if) | Execute the following clause when the Boolean condition is true. |
| [ifz](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-ifz) | Execute the following clause when the numeric value is zero. |
| [ifnz](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-ifnz) | Execute the following clause when the numeric value is non-zero. |
| [else](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-else) | Introduce the alternative clause of an if structure. |
| [then](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-then) | Complete an if, ifz, or ifnz structure. |
| [do](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-do) | Begin a counted loop using a limit and initial index. |
| [loop](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-loop) | Complete a do loop, incrementing its index by one. |
| [+loop](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90--loop) | Complete a do loop using an increment from the stack. |
| [leave](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-leave) | Exit the innermost active do loop. |
| [I](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-I) | Push the current innermost loop index. |
| [J](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-J) | Push the next outer loop index. |
| [-I](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-%E2%80%90I) | Push the remaining range of the innermost loop. |
| [-J](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-%E2%80%90J) | Push the remaining range of the next outer loop. |
| [begin](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-begin) | Begin an indefinite loop structure. |
| [until](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-until) | Repeat a begin block until its Boolean condition is true. |
| [while](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-while) | Continue a begin block while its Boolean condition is true. |
| [repeat](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-repeat) | Complete a begin/while loop. |
| [>r](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90--r) | Move the top data-stack object to the return stack. |
| [r<](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-r%28less%29) | Move the top return-stack object to the data stack. |
| [r@](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-r@) | Copy the top return-stack object to the data stack. |

## Strings

| Word | Function |
| --- | --- |
| [strlen](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-strlen) | Push the length of a String. |
| [strcmp](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-strcmp) | Compare two Strings without regard to case. |
| [strcmpx](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-strcmpx) | Compare two Strings with case sensitivity. |
| [strapp](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-strapp) | Concatenate two Strings. |
| [strcpy](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-strcpy) | Copy String content into a destination J4 object. |
| [strloc](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-strloc) | Return the one-based location of a substring, or zero. |
| [strsubs](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-strsubs) | Extract a substring using one-based positions. |
| [stoi](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-stoi) | Parse a decimal or 0x-prefixed integer String and report success. |
| [strip](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-strip) | Remove leading and trailing whitespace. |
| [sreplace](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-sreplace) | Replace text and limit the result to a maximum length. |
| [sysenv](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-sysenv) | Look up an operating-system environment variable, returning an empty String when it is unset. |

## Signals and dashboards

See [Dashboard widgets](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-widgets) for the common description syntax, placement rules, parameters, generated words, and examples for every available widget.


| Word | Function |
| --- | --- |
| [signal](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-signal) | Send a signal through the current K4 connection. |
| [xexec](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-xexec) | Run a command on a K4 logical unit and wait for acknowledgement. |
| [xexec!](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-xexec%21) | Run a command on a K4 logical unit without waiting for acknowledgement. |
| [xinterrupt](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-xinterrupt) | Send an execution interrupt to a K4 logical unit. |
| [dashboard](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-dashboard) | Create or select a named dashboard. |
| [widget](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-widget) | Create a dashboard widget and its associated J4 words. |
| [twidget](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-twidget) | Create a dashboard widget on a named tab. |
| [tabs](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-tabs) | Assign named tabs to a dashboard cell. |
| [render](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-render) | Render or refresh the current dashboard. |
| [sprite](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-CANVAS#static-objects-and-sprites) | Record subsequent compiled canvas-method drawings as redrawable sprites. |
| [unsprite](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-CANVAS#static-objects-and-sprites) | Return subsequent canvas drawings to static geometry. |
| [mouse-x](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-CANVAS#mouse-position-and-clicks) | Variable containing the latest canvas mouse x coordinate. |
| [mouse-y](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-CANVAS#mouse-position-and-clicks) | Variable containing the latest canvas mouse y coordinate. |
| [dashboard-click](https://github.com/boredowl-public/K4/wiki/J4-Dashboard-Widget-%E2%80%90-CANVAS#mouse-position-and-clicks) | Push the dashboard-local primary-click signal number. |
| [attach](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-attach) | Associate an incoming signal number with a handler word. |
| [detach](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-detach) | Remove a signal-handler association. |
| [list-handlers](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-list%E2%80%90handlers) | List all registered signal handlers. |
| [payload.int8](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-payload.int8) | Read a signed 8-bit value from the current signal payload. |
| [payload.uint8](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-payload.uint8) | Read an unsigned 8-bit value from the current signal payload. |
| [payload.int16](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-payload.int16) | Read a signed 16-bit value from the current signal payload. |
| [payload.uint16](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-payload.uint16) | Read an unsigned 16-bit value from the current signal payload. |
| [payload.int32](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-payload.int32) | Read a signed 32-bit value from the current signal payload. |
| [payload.uint32](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-payload.uint32) | Read an unsigned 32-bit value from the current signal payload. |
| [payload.float](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-payload.float) | Read an IEEE-754 32-bit value from the current signal payload. |
| [payload.double](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-payload.double) | Read an IEEE-754 64-bit value from the current signal payload. |
