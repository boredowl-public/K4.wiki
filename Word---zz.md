# zz

Push the K4 integer zero onto the data stack.

### Stack Notation

`( -- 0 )`

### Example

```k4
zz .
```

This prints `0`.

For ordinary interpreted input, `zz` has the same stack result as entering the numeric literal `0`.

### Compilation behaviour

`zz` is a precedent word, so writing `zz` while compiling a definition executes it immediately. It pushes zero onto the data stack at compilation time and does not compile an operation that will push zero when the new word runs. Use the literal `0` when a compiled definition must push zero at run time.

This unusual behaviour is also used internally by the control-structure implementation. When `ifz` and `ifnz` compile their tests, they explicitly place the `zz` dictionary word into the generated instruction sequence. At run time that sequence uses `zz` to supply the zero against which the condition is compared.

Consequently, `zz` may appear redundant in interactive use, but it is currently an implementation dependency of compiled `ifz` and `ifnz` and should not be removed without changing those words.

### See also

[`ifz`](https://github.com/boredowl-public/K4/wiki/Word---ifz), [`ifnz`](https://github.com/boredowl-public/K4/wiki/Word---ifnz), [`zero`](https://github.com/boredowl-public/K4/wiki/Word---zero), [`state`](https://github.com/boredowl-public/K4/wiki/Word---state)
