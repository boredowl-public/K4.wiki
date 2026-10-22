# send

Send a process-local notification to a running task.

## Stack notation

`( pid signal-number -- )`

## Behaviour

Signal 0 is TERM: run its handler, if any, then terminate. Signal 1 is KILL: terminate without running a TERM handler. Signals 2 upwards invoke the corresponding trap, or are ignored when no trap is installed. The default build provides signals 0–7; `K4_PROCESS_SIGNALS` can configure 2–32 signals.

The ID must name a running task and the signal must be in range. Delivery is asynchronous. Pending notifications use bits: repeated sends of the same signal can coalesce, and different pending signal numbers are serviced in ascending order, not arrival order. There is no payload and no count of repeated events. This is separate from EDDIE application signalling with `signal`, `tsignal` and `signal@`.

## Explanation and worked example

See [K4 tasks](https://github.com/boredowl-public/K4/wiki/K4-Tasks) for task lifetime, shared data, process signals and a complete runnable example.
