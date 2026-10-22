# ?alive

Return true if the task slot is currently running.

## Stack notation

`( pid -- flag )`

## Behaviour

Return false for an inactive slot or invalid task ID, including 0 (the REPL). IDs are reused: a saved ID can later name a different task. Use a saved ID only while managing the corresponding task lifecycle.

## Explanation and worked example

See [K4 tasks](https://github.com/boredowl-public/K4/wiki/K4-Tasks) for task lifetime, shared data, process signals and a complete runnable example.
