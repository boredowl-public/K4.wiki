# lock

Acquire the lock represented by a shared cell, waiting if another live context owns it.

## Stack notation

`( address -- )`

## Behaviour

Create the cell and initialize it to zero before use. All users of the protected shared data must use the same lock. A lock left by a task that has ended can be acquired again; this does not repair any partially updated data. A blocked wait can be interrupted by task termination or REPL interruption.

Reacquiring a lock already owned by this context succeeds, but there is no recursion count: one `unlock` releases it. Avoid nested acquisition and lock use from an interrupting trap that could release the interrupted code’s lock. Store only through the lock words after initialization; treat the owner value as opaque.

## Explanation and worked example

See [K4 tasks](https://github.com/boredowl-public/K4/wiki/K4-Tasks) for task lifetime, shared data, process signals and a complete runnable example.
