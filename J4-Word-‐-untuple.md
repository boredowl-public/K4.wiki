# `untuple`

Deconstruct a tuple onto the data stack.

```text
<tuple> untuple -- <elt0> ... <eltn>
```

The tuple is removed. Element 0 becomes the lowest newly pushed value, and the final element becomes the top of the stack, so the final element is the first one subsequently popped.

## Example

```forth
10 20 30 3 tuple untuple
```

This leaves `10 20 30` on the stack, with `30` on top.

Executing `untuple` on a non-tuple object reports an error.

See also: [`tuple`](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-tuple), [`detuple`](https://github.com/boredowl-public/K4/wiki/J4-Word-%E2%80%90-detuple).
