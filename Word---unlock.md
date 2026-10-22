# unlock

Release a shared lock owned by the calling context.

## Stack notation

`( address -- )`

## Behaviour

Reports `unlock: not the owner` if the cell does not name the caller. Use after `lock` or a successful `try-lock`. One unlock releases the lock even if the owner acquired it more than once. Errors or exceptions do not automatically perform your matching unlock; arrange cleanup when protected work can fail.

## Explanation and worked example

See [K4 tasks](https://github.com/boredowl-public/K4/wiki/K4-Tasks) for task lifetime, shared data, process signals and a complete runnable example.
