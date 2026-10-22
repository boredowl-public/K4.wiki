# fork

Start a task at the word address `xt`. Move the top `n` argument cells into its private data stack, preserving their order; remove those arguments from the caller. Return a task ID. This starts a word; it does not copy the current execution or dictionary.

## Stack notation

`( arg1 ... argN n priority xt -- pid )`

## Behaviour

Only the REPL context may fork, including through a word executed by the REPL. Use `addr worker` for `xt`. Priority is -1, 0 or 1: lower, equal or higher than the REPL on EDDIE; the POSIX build accepts but does not implement priorities. The entry word returning ends the task.

Task IDs are reusable slots from 1 to `contexts - 1`. No free slot reports `fork: no free context` and aborts to the REPL even inside `try`/`catch`. Other checks reject an invalid word, invalid priority or insufficient arguments.

## Explanation and worked example

See [K4 tasks](https://github.com/boredowl-public/K4/wiki/K4-Tasks) for task lifetime, shared data, process signals and a complete runnable example.
