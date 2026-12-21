# `clamp`

**Stack effect** `( x lo hi -- y )`

Limit a signed value to an inclusive interval. Return lo below the interval, hi above it, and x otherwise. Equal bounds are legal. Reversed bounds raise `InvalidArg`. These examples bound a percentage.

### Examples

```forth
-5 0 100 clamp 0 = assert
67 0 100 clamp 67 = assert
105 0 100 clamp 100 = assert
```

[Fixed-point arithmetic](Fixed-point-arithmetic) · [K4 word index](K4-Index-of-words)
