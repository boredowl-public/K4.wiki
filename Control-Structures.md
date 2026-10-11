# Control Structures

K4 control structures are compiled into word definitions. They provide conditional execution, counted loops, and indefinite loops. Opening and closing words must be correctly paired; K4 reports a compilation error for an unmatched structure or when `;` is reached with a structure still open.

## Conditional execution

The general forms are:

```k4
flag if
    true-branch
then
```

```k4
flag if
    true-branch
else
    false-branch
then
```

`if` consumes a flag and takes the true branch for any non-zero K4 value. `ifz` and `ifnz` test specifically for zero or non-zero and preserve the tested value on the data stack. All three forms may use `else` and must close with `then`.

## Counted loops

```k4
limit start do
    loop-body
loop
```

`do` stores the limit and current index on the return stack. `loop` increments the index by one; `loop+` instead consumes an increment from the data stack. `I` reads the nearest loop index and `J` reads the next outer loop index. `-I` and `-J` produce the corresponding limit-minus-index values.

The current counted-loop implementation tests the limit only after running the body, so the body executes once even when `start >= limit`. `loop+` terminates when the updated index reaches or exceeds the limit and is therefore intended for positive increments. `leave` arranges termination at the next loop boundary rather than jumping immediately.

Counted loops use the same return stack exposed by `>r`, `r<`, and `r@`. User values placed there must remain balanced and must not obscure the loop index and limit expected by the control words.

## Indefinite loops

`begin ... until` tests at the end and repeats while its flag is zero:

```k4
begin
    loop-body
    finished-flag
until
```

`begin ... while ... repeat` tests before the second portion of the body and exits when its flag is zero:

```k4
begin
    test-code
    continue-flag
while
    loop-body
repeat
```

## Selector-based execution

`switch` selects one branch by comparing case values with a selector:

```k4
selector switch
    value case
        matching-branch
    endcase
    value case
        matching-branch
    endcase
    default
        fallback-branch
    endcase
endswitch
```

`switch` consumes the selector and retains it for the lifetime of the structure. Each `case` consumes its case value and compares it with that selector. Only the first matching branch executes; `endcase` prevents fall-through to later branches. If no case matches, the optional final `default` branch executes. A switch may have at most one `default`, and no `case` may follow it.

`endswitch` closes the structure and releases its selector. Switches may be nested, and `return` also removes switch state created by the returning word.

See [`switch`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-switch), [`case`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-case), [`default`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-default), [`endcase`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-endcase), and [`endswitch`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-endswitch) for the individual word references.

## Returning from a word

`return` immediately ends the currently executing compiled word:

```k4
: showflag if ." True" return then ." False" ;
```

Only the current word returns; if it was called by another compiled word, its caller continues after the call. Frames opened by the returning word are closed automatically, and counted-loop state created by that word is removed from the return stack. Caller frames and loop state are preserved.

See [`return`](https://github.com/boredowl-public/K4/wiki/Word---return) for the full word reference.

## Stopping execution

`abort` stops the current execution chain and clears both the data and return stacks. `quit` also stops execution and clears the return stack, but preserves data-stack values.

See the [K4 Index of Words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words#control-structures) for the individual word pages.

## Exception handling

```k4
: guarded
    try
        3 throw
    catch
        drop 0
    endtry
;
```

`try ... catch ... endtry` protects a body and handles exceptions from it or words it calls. On success the handler is skipped. On failure the saved stack positions are restored and the exception code is pushed before the handler runs. Built-in runtime failures use code `-1`; `errmsg` supplies their message. A handler can rethrow to an outer `try`. `return` removes handlers belonging to the returning word; `abort`, `quit`, and Ctrl+C are not caught.

See [K4 Exceptions](https://github.com/boredowl-public/K4/wiki/K4-Exceptions) for examples, stack-restoration details, and the five word references.
