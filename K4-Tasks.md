# K4 tasks: fork, coordination and process signals

A task (called a *process* in the implementation) runs a K4 word in its own execution context while the REPL and other tasks can continue. Each task has its own stacks and execution state. The dictionary, variables and objects are shared. Passing an address to a task shares the referenced data; it does not copy that data.

`fork` starts at the supplied word, with the supplied arguments. It does not resume a copy of the caller. There is no automatic return value or join: publish results in shared storage, and use `?alive` to observe completion.

## Availability and scheduling

Run `contexts` to obtain the total context count, including the REPL. The maximum concurrent task count is one less. Current source configurations provide three task slots on POSIX and one on muEDDIE; deployed firmware may differ. The six process words (`fork`, `kill`, `?alive`, `ps`, `send`, `trap`) are available only in builds with more than one context. `contexts`, `pause` and the lock words are registered independently of that option.

On EDDIE, priority -1 is lower than the REPL, 0 is equal, and 1 is higher. The POSIX host accepts these values but schedules without task priorities. K4 execution is serialized by an interpreter lock; scheduling occurs at interpreter handover points and blocking operations. Do not assume two K4 words execute simultaneously, or that a sequence of words is atomic. Long native operations can affect responsiveness. Use timed waits in periodic workers and avoid a high-priority busy loop.

`pause` yields; `10 delay` waits about 10 milliseconds on the supplied host/EDDIE implementations. Neither guarantees an exact execution period. There is no corresponding task `resume` word. `ppause` and `presume` are persistence controls.

## Task-word reference

| Word | Stack effect | Purpose |
| --- | --- | --- |
| [`fork`](https://github.com/boredowl-public/K4/wiki/Word---fork) | `( arg1 ... argN n priority xt -- pid )` | Start a task at the word address `xt` |
| [`kill`](https://github.com/boredowl-public/K4/wiki/Word---kill) | `( pid -- )` | Request orderly task termination by sending process signal 0 (TERM). |
| [`?alive`](https://github.com/boredowl-public/K4/wiki/Word---(question_mark)alive) | `( pid -- flag )` | Return true if the task slot is currently running. |
| [`ps`](https://github.com/boredowl-public/K4/wiki/Word---ps) | `( -- )` | Print the REPL and running tasks with their IDs, priorities and entry-word names. |
| [`send`](https://github.com/boredowl-public/K4/wiki/Word---send) | `( pid signal-number -- )` | Send a process-local notification to a running task. |
| [`trap`](https://github.com/boredowl-public/K4/wiki/Word---trap) | `( xt signal-number -- )` | Install a process-signal handler in the calling task |
| [`contexts`](https://github.com/boredowl-public/K4/wiki/Word---contexts) | `( -- n )` | Return the configured total number of execution contexts, including the REPL. |
| [`pause`](https://github.com/boredowl-public/K4/wiki/Word---pause) | `( -- )` | Yield execution so another waiting context can run. |
| [`lock`](https://github.com/boredowl-public/K4/wiki/Word---lock) | `( address -- )` | Acquire the lock represented by a shared cell, waiting if another live context owns it. |
| [`try-lock`](https://github.com/boredowl-public/K4/wiki/Word---try-lock) | `( address -- flag )` | Attempt to acquire a shared lock without waiting |
| [`unlock`](https://github.com/boredowl-public/K4/wiki/Word---unlock) | `( address -- )` | Release a shared lock owned by the calling context. |

## Lifetime and restrictions

Define the worker, handlers, variables and objects from the REPL before starting a task. Forked tasks cannot compile definitions, create variables/classes/structs, load code, change vocabularies through the restricted words, bind/unbind automatic signal receivers, or start more tasks with `fork`. They execute existing code and operate on existing data.

A task ends when its entry word returns, when it executes `exit`, after an unhandled execution error, or on a termination request. **Inside a task, `exit` ends that task. At the REPL, `exit` ends the K4 environment and can reset an embedded board.** Normal return and task `exit` do not invoke a TERM trap automatically.

`kill` requests TERM. It returns before termination is necessarily complete. Use `?alive` to wait for completion before reusing the task's data. Task IDs are reusable slot numbers; they are not permanent identities. Running out of slots is an error that aborts to the REPL even within `try`/`catch`.

## Sharing data safely

Use a zero-initialized shared cell as a lock. Every participant must use the same lock around the relevant operation. For example, `count @ 1 + count !` spans several words and can lose updates if multiple tasks perform it without coordination.

```k4
variable gate drop
0 gate !
gate lock
(* read or update the protected data here *)
gate unlock
```

A lock already owned by the caller can be acquired again, but is not counted: a single unlock releases it. This is particularly important for traps that interrupt code holding a lock. Keep trap handlers short and use flags to request work in the main loop. If protected code can throw, arrange a matching unlock in its error handling. Recovering a lock after its owner ends does not repair partially written data.

## Two different kinds of signal

Process signals (`send` and `trap`) notify a task on the same interpreter. They have a number but no payload. Signal 0 is TERM, 1 is untrappable KILL, and the default configuration offers 2–7 for application notifications. TERM runs its trap and then ends the task. KILL bypasses TERM cleanup; delivery/termination is still subject to interpreter and platform handling.

Repeated pending notifications of the same number can merge into one. Use shared counters or a queue if every event or payload must be retained. Pending signal numbers are serviced from lowest to highest, not in arrival order. Wait for a worker's readiness flag before sending a notification that requires its trap to be installed.

EDDIE network/application signals (`signal`, `tsignal`, `signal@`, and struct receivers) are a separate facility with signal IDs and payloads. See [Signals](https://github.com/boredowl-public/K4/wiki/Signals) and [Structs](https://github.com/boredowl-public/K4/wiki/K4-Structs).

A task can also own an interrupt vector. Another context cannot take that vector while it is owned; task termination releases its vectors. See [Interrupts](https://github.com/boredowl-public/K4/wiki/K4-Interrupts). An interrupt vector number and a process-signal number belong to different namespaces.

## Worked example: a background counter with notification and cleanup

Run this in a build with `contexts` greater than 1 and at least one free task slot. It uses only one worker, so it fits the current muEDDIE configuration. Start from a session without these definitions, or choose different names. Run the entire example from the REPL/KAT in order.

The worker receives a step of 2 as its one argument. It installs two handlers, announces readiness, and updates the shared counter approximately every 10 ms. The REPL waits for readiness, sends notification 2, waits for acknowledgement, then requests TERM and waits until the worker has ended.

```k4
variable gate drop
variable count drop
variable ready drop
variable noticed drop
variable cleaned drop
variable workerpid drop
0 gate ! 0 count ! 0 ready ! 0 noticed ! 0 cleaned !
: onnotice 1 noticed ! ;
: onstop 1 cleaned ! ;
: worker
  addr onnotice 2 trap
  addr onstop 0 trap
  1 ready !
  begin
    gate lock
    dup count @ + count !
    gate unlock
    10 delay
  0 until
;
: waitready begin 1 delay ready @ until ;
: waitnotice begin 1 delay noticed @ until ;
: waitstopped begin 1 delay workerpid @ ?alive 0 = until ;
2 1 0 addr worker fork workerpid !
waitready
workerpid @ 2 send
waitnotice
noticed @ .
workerpid @ kill
waitstopped
cleaned @ .
gate lock count @ gate unlock .
workerpid @ ?alive .
```

The four printed values are:

1. `1`: the notification handler acknowledged signal 2.
2. `1`: the TERM handler performed its cleanup action.
3. A positive even number: the counter's final value, dependent on scheduling.
4. `0`: the worker is no longer alive.

In `2 1 0 addr worker fork`, `2` is the argument, `1` is the argument count, `0` is the priority, and `addr worker` supplies the entry word. The returned ID is saved in `workerpid`. The worker retains its step on its private stack; each iteration duplicates it for the addition. The handlers have stack effect `( -- )` and do not consume that step.

The readiness and acknowledgement waits avoid guessing how long startup or delivery takes. These small demonstration waits have no timeout: production code should add a deadline and detect a worker that dies before announcing readiness or acknowledging a request. The final counter read uses the same lock as the writer; keep that pattern when reading while a worker is running too.

## Validation scope

This example and the existing process regression were run against the current POSIX interpreter. Host validation covers argument transfer, coordination, notification and termination behaviour; it does not validate EDDIE priority timing or physical hardware operation.
