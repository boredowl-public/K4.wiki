# contexts

Return the configured total number of execution contexts, including the REPL.

## Stack notation

`( -- n )`

## Behaviour

A result of 1 means REPL only. At most `n - 1` tasks can run at once; this is capacity, not the current free-slot count. The current POSIX configuration provides 4 contexts and muEDDIE provides 2. Other builds may differ. `fork`, `kill`, `?alive`, `ps`, `send` and `trap` are compiled in only when `K4_CONTEXTS > 1`.

## Explanation and worked example

See [K4 tasks](https://github.com/boredowl-public/K4/wiki/K4-Tasks) for task lifetime, shared data, process signals and a complete runnable example.
