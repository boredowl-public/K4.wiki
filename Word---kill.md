# kill

Request orderly task termination by sending process signal 0 (TERM).

## Stack notation

`( pid -- )`

## Behaviour

The task runs its TERM handler, if installed, then ends. This request is asynchronous: poll `?alive` to observe completion. A valid but inactive task slot is a no-op; a number outside the task-slot range is an error. To bypass TERM cleanup, use `pid 1 send`; this still does not constitute a synchronous join.

## Explanation and worked example

See [K4 tasks](https://github.com/boredowl-public/K4/wiki/K4-Tasks) for task lifetime, shared data, process signals and a complete runnable example.
