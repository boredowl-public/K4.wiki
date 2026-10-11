# return

Exit the currently executing compiled word immediately.

### Stack Notation

`( -- )`

### Example

```k4
: showflag if ." True" return then ." False" ;
true showflag
false showflag
```

This prints `True` and then `False`.

`return` affects only the compiled word in which it executes. If that word was called by another compiled word, execution resumes in the caller after the call.

Any frames opened by the returning word are closed automatically. Arguments and locals belonging to those frames are discarded, and counted-loop state created by the word is removed from the return stack. Frames and loop state belonging to callers are preserved.

Using `return` outside a compiled word reports an error.

### See also

[`if`](https://github.com/boredowl-public/K4/wiki/Word---if), [`else`](https://github.com/boredowl-public/K4/wiki/Word---else), [`then`](https://github.com/boredowl-public/K4/wiki/Word---then), [Code Frames](https://github.com/boredowl-public/K4/wiki/K4-Frames)

`return` also removes active exception handlers belonging to the returning word, including when returning from inside `try`. See [K4 Exceptions](https://github.com/boredowl-public/K4/wiki/K4-Exceptions).
