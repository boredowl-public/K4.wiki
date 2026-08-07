# &

Suppress automatic dereferencing for the next direct variable. A direct numeric variable normally pushes its value, while a direct string variable copies its contents to `StringBuffer`. Prefixing that variable with `&` makes it push its parameter address instead.

The effect applies only to the next variable access and is then cleared.

### Stack Notation

`( -- )`

The following variable supplies the resulting address.

### Example

```k4
& counter
```

If `counter` is marked direct, `counter` alone loads its value; `& counter` pushes the address at which the value is stored.

### See also

[`String Handling`](https://github.com/boredowl-public/K4/wiki/String-Handling), [`variable`](https://github.com/boredowl-public/K4/wiki/Word---variable), [`flags`](https://github.com/boredowl-public/K4/wiki/Word---flags), [`fetch`](https://github.com/boredowl-public/K4/wiki/Word---fetch)
