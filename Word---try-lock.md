# try-lock

Attempt to acquire a shared lock without waiting. Return true on success and false if another live context owns it.

## Stack notation

`( address -- flag )`

## Behaviour

The cell must have been initialized to zero. Success includes a lock already owned by this context or left by an ended task. On success, this context owns the lock and must eventually `unlock` it. There is no recursion count.

## Explanation and worked example

See [K4 tasks](https://github.com/boredowl-public/K4/wiki/K4-Tasks) for task lifetime, shared data, process signals and a complete runnable example.
