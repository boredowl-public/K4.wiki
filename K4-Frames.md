# K4 Frames

Frames give a K4 word a private working area on the data stack. A frame has:

- arguments supplied by its caller;
- numbered local values reserved while the frame is active; and
- a protected working stack above those locals.

Closing the frame restores the caller's stack. A word can either discard its frame with `}` or return selected values with `->}`.

## Named arguments and locals

Use `arg` and `local` before `{` to name the frame's argument values and local slots. The compiler supplies the argument/local counts automatically; do not also write numeric counts.

```k4
: difference arg left right {
    |left |right -
    1 ->}
;

10 3 difference
```

This leaves `7`. Names follow the caller's stack order: `left` names 10 and `right` names 3. The rightmost argument is still numeric argument 1. The equivalent numbered definition is:

```k4
: difference-n 2 0 {
    2 () 1 () -
    1 ->}
;
```

Declarations omit the vertical bar; references include it. `|left` copies the argument's value onto the working stack each time it appears. It does not consume or modify the protected argument.

### A local name denotes a slot, not its contents

```k4
: scaled arg reading factor local product {
    |reading |factor * |product #st
    |product #ld 1 +
    1 ->}
;

6 7 scaled
```

This leaves `43`. `product` is local slot 1. Its reference `|product` pushes **1**, so `|product #st` stores a value and `|product #ld` fetches it. `|product` by itself does not fetch the stored 42. It is a frame-local index, not an address for `@` or `!`.

| Expression | Effect |
| --- | --- |
| `\|reading` | Copy the named argument value |
| `\|product` | Push the named local's slot number |
| `value \|product #st` | Store a value in that local |
| `\|product #ld` | Copy the local's value onto the working stack |

Local slots are numbered in declaration order, starting at 1. Initialise each before reading it. Naming locals does not change their lifetime or initialisation rules.

### Declaration forms

```text
arg a b { ... }                    arguments only
local temporary { ... }            locals only
arg a b local temporary { ... }    arguments and locals
```

Each `arg` or `local` list must contain at least one name. An argument list ends with `local` or `{`; a local list ends with `{`. Comments `(* ... *)` may appear among the names. Numeric frames such as `2 1 {` remain supported.

Names must be new, unqualified identifier tokens, not numbers or existing dictionary words: for example, `arg dup {` is rejected because `dup` is already a word. An argument and local cannot share a name within the same declaration. Frame-symbol names currently have a **13-character maximum** and cannot contain `|`. This is narrower than the 14-character device-symbol limit.

### Scope and nested frames

Only symbols belonging to the innermost frame can be used. To use an outer value in an inner frame, copy it onto the working stack first and declare it as an inner argument:

```k4
: twice arg outerval {
    |outerval
    arg innerval {
        |innerval 2 *
        1 ->}
    1 ->}
;

9 twice
```

This leaves `18`. Referring to `|outerval` inside the inner frame is an error. These names are not global variables, object members or closures, and another word cannot refer to its caller's argument names.

For ordinary nesting, `}` closes the compiler's innermost frame scope. Compiled `->}` deliberately retains that scope to permit alternative return paths; do not assume that an outer symbol becomes accessible in the following source after an inner `->}`. Returning a result and immediately closing the outer frame, as above, works without an outer-symbol reference.

### Returning early

`->}` closes a frame and returns values **to the surrounding stack**. It does not by itself exit the enclosing word. Use `return` as well when an early branch must finish the word:

```k4
: nonnegative arg inputval {
    |inputval 0 < if
        0 1 ->} return
    then
    |inputval 1 ->}
;

-4 nonnegative
9 nonnegative
```

These calls leave `0 9`. Each executed path closes the frame exactly once. A plain `return` is not a substitute for the frame close.

### Interpreted use and storage

Named frames also work directly at the prompt:

```k4
4 arg operand { |operand |operand * 1 ->}
```

This leaves `16`; `operand` is no longer available after the interpreted frame closes.

For compiled definitions, the names are temporary compiler bookkeeping and are removed at `;`. Argument references compile to a numeric argument fetch, and local references compile to a numeric slot literal. The names create no permanent dictionary words and require no runtime name search. The generated code and runtime argument/local storage still occupy their normal space. `{?` reports numbered slots, not the original names.

### Relationship to node-name symbols

The same `|name` notation also refers to device symbols. Frame symbols in the current definition are considered first; if one is found but belongs to the wrong frame, that is a scope error rather than a fallback to a device. Use distinct names for frame values and nodes to avoid confusion.

Frame arguments compile to slot access. Device symbols retain their names for a fresh address lookup at runtime. These are different meanings of the same reference notation; declaring `arg` or `local` does not register a node.

## Opening a numbered frame

The general form is:

```k4
argument-values number-of-arguments number-of-locals {
    frame-words
}
```

For example, a word taking two arguments and reserving one local begins:

```k4
: example 2 1 {
    (* frame body *)
} ;
```

The argument and local counts are consumed by `{`. The argument values remain protected below the frame boundary, and the requested local slots are reserved immediately above them.

K4 supports nested frames. The implementation can hold up to `MAXPARAM` active frames, currently 32.

## Arguments

Arguments are numbered from 1. Argument 1 is the most recently pushed, rightmost argument at the call site.

```k4
: show-pair 2 0 {
    1 () . space
    2 () .
} ;

10 20 show-pair
```

This prints `20 10`.

`n ()` copies argument `n` onto the frame's working stack. It does not remove the protected argument. An index outside `1..number-of-arguments` produces an invalid frame-argument error.

## Locals

Locals are also numbered from 1:

- `value n #st` consumes `value` and stores it in local `n`.
- `n #ld` copies local `n` onto the working stack.

Local slots exist only until the frame closes. Initialise a local with `#st` before reading it; its initial implementation value is diagnostic and must not be treated as program data.

```k4
: doubled 1 1 {
    1 () 2 * 1 #st
    1 #ld 1 ->}
;

7 doubled
```

After `doubled`, the caller has `14` on its stack.

## Closing a frame

`}` closes the current frame without returning values. It removes:

- all argument values belonging to the frame;
- all local slots; and
- every temporary value left on the frame's working stack.

```k4
: consume 1 0 {
    1 () .
} ;
```

The closing `}` leaves no result for the caller.

To return values, place them on the frame's working stack, push the number of results, then use `->}`:

```k4
: bounds 1 0 {
    1 () 1 -
    1 () 1 +
    2 ->}
;
```

`10 bounds` returns `9 11` in that order. `->}` temporarily protects the selected values, closes the frame, and restores them to the caller's stack in their original order.

## Inspecting a frame

`{?` prints the active frame's argument and local counts and the current value of each argument and local. It does not change the data stack.

This is a diagnostic operation; use `stack` separately when the ordinary working-stack values are also needed.

## Frame words

| Word | Function |
| --- | --- |
| [`arg`](Word%E2%80%90%E2%80%90%E2%80%90arg) | Declare names for the following frame’s arguments. |
| [`local`](Word%E2%80%90%E2%80%90%E2%80%90local) | Declare names for the following frame’s local slots. |
| [`\|name`](K4-Frames#named-arguments-and-locals) | Fetch a named argument or push a named local slot index. |
| [`{`](https://github.com/boredowl-public/K4/wiki/Word---%7B) | Open a frame with declared argument and local counts. |
| [`}`](https://github.com/boredowl-public/K4/wiki/Word---%7D) | Close a frame and discard its contents. |
| [`->}`](https://github.com/boredowl-public/K4/wiki/Word----(greater)%7D) | Close a frame while returning selected values. |
| [`()`](https://github.com/boredowl-public/K4/wiki/Word---()) | Copy a numbered argument to the working stack. |
| [`#st`](https://github.com/boredowl-public/K4/wiki/Word:-(hash)st) | Store a value in a numbered local. |
| [`#ld`](https://github.com/boredowl-public/K4/wiki/Word:-(hash)ld) | Load a numbered local. |
| [`{?`](https://github.com/boredowl-public/K4/wiki/Word---%7B(question_mark)) | Print the current frame's arguments and locals. |
