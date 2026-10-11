# K4 Exceptions

K4 provides structured exception handling with `try ... catch ... endtry`. A word can raise an exception with `throw`, and runtime failures can be handled by the same mechanism.

## Basic example

```k4
: check dup 100 > if 3 throw then ;

: checked
    try
        check
    catch
        -1 = if errmsg .s then
        drop 0
    endtry
;

50 checked .      (* 50 *)
150 checked .     (* 0 *)
```

`check` leaves its input unchanged unless it is greater than 100, when it throws code `3`. In `checked`, successful execution skips the handler. On failure, the handler receives the exception code above the input that was present at `try`. The comparison consumes the code; the handler prints the message for a built-in failure (`-1`), drops the original input, and supplies `0` instead.

## Syntax and normal execution

```k4
: example
    try
        protected-body
    catch
        exception-handler
    endtry
    following-code
;
```

Here `protected-body`, `exception-handler`, and `following-code` stand for your own code. `try`, `catch`, and `endtry` are compile-only control words: use them inside a word definition, with all three correctly paired. They can be nested.

If the body completes normally, its results remain on the stack, the handler is skipped, and execution continues after `endtry`. No success code is pushed automatically.

If the body or a word it calls raises an exception, execution leaves the failing code and enters the nearest active handler, immediately after `catch`. The handler must consume, use, or rethrow the exception code. When the handler finishes, execution continues after `endtry`.

## Exception codes and messages

| Code | Meaning |
| --- | --- |
| `0` | `0 throw` consumes the zero and continues without an exception. |
| `-1` | A built-in runtime failure, such as a stack fault, failed `assert`, or I2C error reported through `EFAIL`. |
| Other non-zero code | An exception raised explicitly by `<code> throw`. Use positive codes for application exceptions to keep them distinct from built-in failures. |

Inside a handler, `errmsg` pushes the failure message as a string address. It does not consume the exception code. Print the message with `errmsg .s`:

```k4
: guarded-assert
    try
        false assert
    catch
        drop
        errmsg .s
    endtry
;
guarded-assert     (* prints Assert Failed *)
```

For an explicit throw, the message is `Exception <code>`. `errmsg` uses the shared system string buffer, so print or copy the message before another operation overwrites that buffer. Read it while handling the failure; it is not a separate persistent exception object.

## Stack restoration

When an exception is caught, K4 restores the saved data-stack, return-stack, frame-stack, and switch-stack positions from entry to `try`, then pushes the exception code onto the data stack. Extra values pushed by the protected body are discarded. Frames opened after `try` are unwound.

```k4
: restored
    10 20
    try
        30 40 7 throw
        50
    catch
        (* stack: 10 20 7 *)
    endtry
;
restored          (* stack: 10 20 7 *)
```

The values `10 20` were already present at `try`; `30 40` are discarded and `50` is never executed.

**Restoration saves stack positions, not copies of every value.** Values below those positions remain available provided the protected code has not overwritten their slots. Do not rely on recovery of values that the body consumed and replaced. Exception handling also does not undo writes to variables or memory, output, or hardware operations.

## Nested handlers and rethrowing

The nearest active `try` handles the exception. Its handler is no longer active when the catch body runs, so a new exception or rethrow from that handler passes to an outer `try`, including one in a calling word.

```k4
: inner
    try
        5 throw
    catch
        throw
    endtry
;

: outer
    try
        inner
    catch
        1000 +
    endtry
;
outer .           (* 1005 *)
```

Here the inner handler leaves the received code on the stack and immediately rethrows it. If you inspect or consume a code before rethrowing, preserve it with `dup` or push the code again.

## Returning and stopping

`return` inside a protected body or handler exits the current word normally and removes its active handler state. It leaves no stale handler to catch a later failure. Normal stack results are retained:

```k4
: early
    try
        11 return
    catch
        drop 99
    endtry
    22
;
early .           (* 11 *)
```

`abort`, `quit`, and Ctrl+C (`^C`) are not caught. They retain their normal stop behavior.

An uncaught explicit exception prints `Exception <code>` and the REPL recovers as it does for other errors. Uncaught built-in failures retain their normal error reporting.

## Interrupts

Interrupt execution keeps its own exception state. An interrupt cannot catch the foreground's exception, and the foreground cannot catch an interrupt's exception. Handle failures within the execution context where they occur.

## Word reference

- [`try`](https://github.com/boredowl-public/K4/wiki/Word---try): begin a protected body.
- [`catch`](https://github.com/boredowl-public/K4/wiki/Word---catch): begin its exception handler.
- [`endtry`](https://github.com/boredowl-public/K4/wiki/Word---endtry): close the structure.
- [`throw`](https://github.com/boredowl-public/K4/wiki/Word---throw): raise a non-zero exception code.
- [`errmsg`](https://github.com/boredowl-public/K4/wiki/Word---errmsg): obtain the failure message.

See also [Control Structures](https://github.com/boredowl-public/K4/wiki/Control-Structures), [K4 Interrupts](https://github.com/boredowl-public/K4/wiki/K4-Interrupts), and [K4 Index of Words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words).
