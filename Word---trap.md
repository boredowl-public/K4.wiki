# trap

Install a process-signal handler in the calling task. Use `0` for `xt` to restore the default action.

## Stack notation

`( xt signal-number -- )`

## Behaviour

Only forked tasks may use `trap`. There is no task-ID argument. Signal 1 (KILL) cannot be trapped. TERM (0) always terminates the task after its handler returns; other signals resume the interrupted task.

Use a short handler with stack effect `( -- )`. No signal number or payload is pushed for it. The interpreter saves and restores execution state and stack pointers, but does not copy the underlying stack cells: do not consume or overwrite the interrupted task’s values. Handlers are not nested within the same task. A handler error is reported; it does not replace the interrupted task’s saved error state.

Install traps before publishing a readiness flag. A sender must wait for readiness if it depends on a handler being installed. Prefer handlers that set a flag; perform longer work in the task’s normal loop.

## Explanation and worked example

See [K4 tasks](https://github.com/boredowl-public/K4/wiki/K4-Tasks) for task lifetime, shared data, process signals and a complete runnable example.
