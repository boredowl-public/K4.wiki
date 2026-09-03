# KAT Arrays

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

J4 arrays (`J4Array`/`J4DynamicArray`) are multi-dimensional, mutable, reference objects — like Records, copies of an array value all address the same underlying storage, so mutating an array through one reference is visible through every other reference to it (a `constant`-bound name included).

## Creating an array

### Static arrays: `array`

`<d1> .. <dn> <n> array <name>`

Defines `<name>` as a fixed-size array with `n` dimensions, sized `d1` × `d2` × ... × `dn`. All cells start unassigned. `array` is a defining word (like `variable`/`constant`) — it consumes the following token as the new word's name.

```forth
3 4 2 array grid          ( a 3x4 array named grid )
```

### Dynamic arrays: `dynarray`

`<d1> .. <dn-1> <n> dynarray <name>`

Defines `<name>` as an array with `n` dimensions where the first `n-1` are fixed-size (`d1..dn-1`) and the highest (last) dimension starts at size 0 and grows only via `append`.

```forth
1 dynarray log             ( n=1 needs no d values: a plain 1-D dynamic array )
4 2 dynarray rows          ( 2-D: 4 fixed columns, rows grow via append )
```

Once named, typing `<name>` pushes the array object itself directly (its executor is like `constant`'s) — no `fetch`/`@` step needed.

## Storing and fetching: `!` and `@`

`!` and `@` (and their `store`/`fetch` aliases) are overloaded to work on arrays as well as ordinary variables:

* `<object> <p> <q> .. <z> <array-object> !` — store `object` at index `(p,q,..,z)`. `n` index values required, one per dimension (0-based), each within bounds.
* `<p> <q> .. <z> <array-object> @ -> <object>` — fetch the value at index `(p,q,..,z)`. Works the same for static and dynamic arrays. The position must have been assigned (or appended to).

```forth
0 0 42 grid !
0 0 grid @ .               ( prints 42 )
```

Storing directly (`!`) into a `dynarray` is refused — dynamic arrays can only grow via `append` (see `arrayfreeze` below for a way around this).

## Growing a dynamic array: `append`

`<d1> .. <dm> <array-object> append`

Appends one slice to a dynamic array, growing its highest dimension by 1. `m` is the product of the array's static dimensions — a purely 1-D dynamic array takes 1 value per append; a `4`-static 2-D dynamic array takes 4 values per append (one full row).

```forth
1.0 log append
2.0 log append              ( log now has 2 elements )
```

## Filling and clearing

### `arrayfill`

`<object> <array-object> arrayfill`

Fills every cell of a **static** array with independent copies of `object` — each cell gets its own copy, not a shared reference. Refused on a dynamic array (its extent comes from `append`, not `arrayfill`).

### `arrayclear`

`<array-object> arrayclear`

* On a **dynamic array**: drops every appended slice and resets the growing dimension back to 0 (same effect as a fresh `dynarray`, but keeping the same object identity).
* On a **static array**: unassigns every cell, keeping its declared shape.

## Freezing a dynamic array: `arrayfreeze`

`<array-object> arrayfreeze -> <array-object>`

Converts a Dynamic Array into a fixed-size static Array **in place**, at its current length — the same object, just relabelled, so anything else still holding a reference to it sees the change too. Every value already appended stays exactly where it is. After freezing:

* `append` no longer works on it (it's no longer a Dynamic Array).
* `!`/`arrayput` now work on it, since it's a static Array.

```forth
1 dynarray log
1.0 log append
2.0 log append
3.0 log append
log arrayfreeze              ( log is now a fixed 3-element static array )
```

## Dimension size: the `.size` method

`<d> <array-object>.size -> <size>`

Pushes the current size of dimension `d` (0-based). Works on both static and dynamic arrays — for the growing dimension of a dynamic array it reports the current appended length, live, whether or not it has been frozen yet.

```forth
0 grid.size .                ( prints 3 )
1 grid.size .                ( prints 4 )
0 log.size .                 ( prints however many elements have been appended )
```

This uses the same `word.method` dot syntax as other private-method words in J4 (e.g. `payload.int8`); it works both typed directly and inside a `:` definition.

## Iterating: `'`, `apply`, `arrayput`

### `'` (tick)

`' <word> -> <word-ref>`

Pushes a reference to `<word>` onto the stack **without** executing it — general first-class-word infrastructure (reuses the same deferred-token mechanism `debugw`/`forget` use to grab the following identifier unexecuted).

### `apply`

`<word> <array-object> apply`

Walks every element of the array in declared dimension order (the same order `.` prints them in), pushing each element and invoking `<word>`'s function directly. `apply` neither collects nor reshapes anything — `word` is entirely responsible for its own stack behaviour (consume, transform, accumulate, produce N outputs); whatever's left on the stack when `apply` finishes is on you. An empty dynamic array is simply a no-op.

While `word` runs, `apply` makes the array and the current position available on the **return stack** (not the data stack — the same idiom `do`/`loop` use for `I`/`J`), so `word` can call `arrayput` to write a result back into the same position. Each element gets a fresh push/pop cycle around the invocation (in a `finally`, so it's cleaned up even if `word` throws) — nothing accumulates across the array, and nothing lingers if `word` never calls `arrayput`. This does assume `word` keeps its own return-stack usage balanced (no stray `>r` without a matching `r>`), same requirement as any word used inside a `do`/`loop`.

### `arrayput`

`<value> arrayput`

Called from inside the word `apply` invokes: stores `value` back into the array `apply` is currently iterating over, at the current position. Only works on **static** arrays (`arrayfreeze` a dynamic array first if you need to map it in place).

```forth
3 1 array v
1.0 0 v !
2.0 1 v !
3.0 2 v !

: double  2.0 * arrayput ;

' double v apply             ( v is now 2.0 4.0 6.0 )
```

## Printing: `.`

`.` renders arrays as nested bracket notation reflecting their shape, e.g. a 2×3 array prints as `[[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]]`, rather than a bare type summary. An unassigned static-array cell prints as `_`. A dynamic array prints only its currently-appended slices.

## Summary table

| Word | Stack effect | Notes |
|---|---|---|
| `array` | `<d1>..<dn> <n> array <name>` | Defines a fixed-size array |
| `dynarray` | `<d1>..<dn-1> <n> dynarray <name>` | Defines a growable array; `n=1` needs no d values |
| `!` / `store` | `<obj> <p>..<z> <array-object> !` | Store by index; refused on a dynarray |
| `@` / `fetch` | `<p>..<z> <array-object> @ -> <obj>` | Fetch by index; works on both kinds |
| `append` | `<d1>..<dm> <array-object> append` | Grow a dynarray by one slice |
| `arrayfill` | `<obj> <array-object> arrayfill` | Fill every cell (static only) with copies |
| `arrayclear` | `<array-object> arrayclear` | Empty a dynarray, or unassign a static array's cells |
| `arrayfreeze` | `<array-object> arrayfreeze -> <array-object>` | Convert a dynarray to a fixed-size static array, in place |
| `.size` | `<d> <array-object>.size -> <size>` | Current size of dimension `d` |
| `'` | `' <word> -> <word-ref>` | Push a word reference without executing it |
| `apply` | `<word> <array-object> apply` | Feed every element to `<word>`, one at a time |
| `arrayput` | `<value> arrayput` | Inside an applied word: store back at the current position (static only) |
| `.` | `<array-object> . -> console` | Print an array's contents as nested brackets |
