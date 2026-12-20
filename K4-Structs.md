# Structs in K4

For the desktop implementation, see [Structs in J4](J4-Structs), including local members and automatic reception.

For direct access to packed buffers, see [`@16`](Word---@16) and [`!16`](Word---!16). [Compact K4](Compact-K4-and-packed-memory) can use these words when generating telemetry from a typed model.

A struct is a named, packed binary layout with field accessors. It can also have
K4-defined methods and ordinary class fields and parameters outside its payload.
This makes a struct useful both as a signal payload and as the object that handles
an incoming message.

This page describes the current development implementation. Older firmware may
not include struct extensions or `signal-bind`, `signal-unbind` and `signal-run`.
Automatic mailbox dispatch requires the shared EDDIE runtime. The extensions
below describe **K4**; sharing a wire layout with J4 does not imply that J4 has
these additional methods or receiver words.

## Define the payload

```forth
." sequence:u16,temp:i16,state:u8" struct Reading
Reading sample

42 sample.sequence!
-125 sample.temp!
1 sample.state!
sample.temp .
```

`struct` consumes a definition string and the following type name. The type then
constructs a named, zero-initialised instance. Define types and construct instances
at interpreter level. Construction does not leave the instance on the stack;
executing `sample` afterward pushes its instance reference.

| Field | Offset | Bytes | Meaning in this example |
| --- | ---: | ---: | --- |
| `sequence:u16` | 0 | 2 | Unsigned sequence number |
| `temp:i16` | 2 | 2 | Signed temperature in tenths of a degree |
| `state:u8` | 4 | 1 | Application-defined state |

The payload is **5 bytes**, with no padding. Multibyte values are little-endian.
The units and meanings are application conventions; the metadata specifies only
names, types and array lengths.

Supported types are `i8`, `u8`, `i16`, `u16`, `i24`, `u24`, `i32`, `u32`, and
`f32` (IEEE-754 binary32). Reading/writing `f32` requires floating-point support.
Integer stores retain the low bits; validate values if truncation is unwanted.

Arrays use `*count` and zero-based indexes:

```forth
." samples:i16*4" struct Samples
Samples readings
123 0 readings.samples[!]
0 readings.samples[] .
```

Scalar payload field names can be up to 12 characters; array field names up to 10,
so generated selectors fit K4's identifier limit. Names must be unique. Built-in
payload method names such as `bytes`, `size`, `meta`, `constructor` and `receive`
are reserved by the definition parser.

## Generated methods

| Operation | Stack effect | Meaning |
| --- | --- | --- |
| `sample.temp` | `( -- value )` | Read a scalar |
| `sample.temp!` | `( value -- )` | Write a scalar |
| `readings.samples[]` | `( index -- value )` | Read an array element |
| `readings.samples[!]` | `( value index -- )` | Write an array element |
| `sample.bytes` | `( -- address )` | Address of packed payload bytes |
| `sample.size` | `( -- length )` | Exact packed payload size |
| `sample.copy!` | `( source-address -- )` | Copy exactly `.size` bytes into the payload |
| `sample.meta` | `( -- string-address )` | Original payload definition string |
| `sample.constructor` | `( -- string-address )` | Type/instance construction metadata |
| `sample.receive` | `( source signum length address -- )` | Checked payload load plus reception metadata; requires local `source` and `signum` parameters |

Use `.bytes`, **not the instance reference**, as a signal payload address.
`.copy!` takes no length: the caller must establish that its source contains enough
bytes. It changes only the packed payload, not extra fields or parameters.
`.receive` requires an exact size match and validates before changing the object.

## Add methods

```forth
: Reading.adjust _.temp + _.temp! ;
: Reading.temperature _.temp ;

5 sample.adjust
sample.temperature .
```

Inside a method, `_.name` selects a member of the current receiver. Methods can
call generated accessors or other methods. They are shared by all instances,
including those constructed before the method was defined.

Methods can be redefined. Existing instances, compiled callers and saved method
references see the replacement; `forget` can restore an earlier method definition.
Nested calls restore the previous receiver on return. For example:

```forth
addr sample.temperature execute .
." sample.temperature" lookup execute .
```

The reference remembers `sample` as its receiver. See [Classes in K4](K4-Classes)
for general method, visibility and reference rules.

## Add non-payload state

Extra members use the ordinary class declarations:

```forth
7 parameter Reading.destination
Reading.sent field

: Reading.send
    _.destination 0x8080 _.size _.bytes tsignal
    _.sent @ 1 + _.sent !
;
: Reading.sent-count _.sent @ ;

Reading outgoing
42 outgoing.sequence!
-125 outgoing.temp!
1 outgoing.state!
outgoing.send
outgoing.sent-count .
9 outgoing.destination.set
```

`destination` is a public per-instance parameter, initially 7; its setter is
`.destination.set`. `sent` is a private per-instance field, initially zero;
`_.sent` gives its address within methods. This differs from a packed payload
field such as `temp`, whose getter returns a value and whose setter is `.temp!`.
The count records successful send attempts, not acknowledgement by the recipient.

Storage remains one allocation:

```text
[ packed payload ][ cell-sized extra fields and parameters ]
  sent/copied       local state, never part of .bytes/.size
```

Ordinary class constants and shared variables also use the class member machinery.
Added member names must not collide with existing accessors or methods.

### Members added after construction

The rules match ordinary K4 classes:

- New declarations increase storage only for future instances.
- Existing instances retain their original payload and earlier member slots.
- Accessing a new slot through an old instance reports `Member requires instance storage`.
- Methods can still be added or changed after construction.

In the example, `outgoing` has the extra slots. The earlier `sample` does not, so
it cannot use `.destination` or the new `.send` method. Declare local state before
constructing the instances that need it. `forget` does not recycle later member
slot numbers into older instances.

## Complete sender example

Run this in a fresh sender session. The receiver below has the same **payload**
layout; its extra local members may differ.

```forth
." sequence:u16,temp:i16,state:u8" struct Reading
7 parameter Reading.destination

: Reading.send
    _.destination 0x8080 _.size _.bytes tsignal
;
: Reading.broadcast
    0x8080 _.size _.bytes signal
;

Reading outgoing
42 outgoing.sequence!
-125 outgoing.temp!
1 outgoing.state!
outgoing.send
```

`tsignal` receives `( destination signum length address -- )`; runtime `signal`
receives `( signum length address -- )` and broadcasts. Only the five packed bytes
are sent. A successful send does not mean the remote application acknowledged it.

## Complete receiver example: static metadata and automatic dispatch

Run this separately on the receiving EDDIE device, whose logical address is 7
for the sender example. The layout is known locally; no metadata exchange is
needed.

```forth
." sequence:u16,temp:i16,state:u8" struct Reading
0 parameter Reading.source
0 parameter Reading.signum
Reading.seen field

: Reading.received
    _.seen @ 1 + _.seen !
    _.temp .
    _.source .
;
: Reading.count _.seen @ ;

Reading incoming
0x8080 incoming signal-bind
8 vector signal-run
true 8 ienable
```

An arriving `0x8080` signal now updates `incoming` and calls `incoming.received`.
`incoming.source` identifies the sender; `incoming.signum` holds the signal
number. `incoming.count` reports the number of handled messages.

`source` and `signum` must be **non-payload parameters**, allocated before the
receiver is constructed. They are required even if the handler does not inspect
them. `.received` is a K4-defined method with stack effect `( -- )`. The handler
must not call `signal@` or `signal-` for its current message: it is already copied
and released.

### Dispatch sequence and failure behaviour

1. Select the registered instance for the signal number.
2. Validate its static layout and exact payload length.
3. Copy the bytes into the instance and update its `source` and `signum` parameters.
4. Release the mailbox entry.
5. Invoke the current `.received` method on that instance.

| Situation | Result |
| --- | --- |
| No registered receiver | Consume the signal without a callback |
| Wrong payload size | Consume it and report an error; receiver payload and metadata remain unchanged |
| Valid signal | Copy, release, then invoke `.received` |
| Handler error | Report/propagate the error; the released message's successor is not discarded |
| Nested `signal-run` during a handler | No-op; pending messages are scheduled afterward |
| Empty mailbox | No-op |
| Message already manually claimed | Report an error; do not take over the claim |

The receiver owns its copy, so the mailbox storage can be reused. The next
successful reception replaces the object's payload; copy any history you need
to retain. Avoid mixing automatic dispatch and manual claiming of the same mailbox.

### Registration, vectors and lifetime

| Word | Stack effect | Purpose |
| --- | --- | --- |
| [`signal-bind`](Word---signal-bind) | `( signum instance -- )` | Register or replace the receiver for one signal number |
| [`signal-unbind`](Word---signal-unbind) | `( signum -- )` | Disable that registration |
| [`signal-run`](Word---signal-run) | `( -- )` | Dispatch one available signal; normally invoked by a vector |

Registrations select **instances**, not just types. Two instances of one type
can serve different signal numbers. One number has one receiver. Registration
configuration belongs to the REPL context. Rebinding reuses its registry entry;
a new number allocates a small dictionary record.

The dispatcher does not silently replace existing vector handlers. Use the
existing [signal-vector routing](K4-Interrupts#interrupts-fired-by-received-signals):

- `0x8080`–`0x808F` use vector 8 when assigned and enabled; groups continue through
  vector 31 for `0x81F0`–`0x81FF`.
- Other application signals, or groups without an available mapped handler,
  fall back to vector 3. Install `3 vector signal-run true 3 ienable` for these.
- Reserved system signals keep their firmware handling and bypass this dispatcher,
  even if a receiver has been registered for their numbers.

`signal-run` handles one message, then schedules the remaining head. Calling it
from foreground code is also possible. It is installed by EDDIE startup; plain
host K4 has the struct and registration words but no physical mailbox dispatcher.

`forget` removes reclaimed registry entries and clears references to reclaimed
instances. Restart clears all registrations. Rebinding/unbinding is not an undo
log: forgetting later code does not restore a previously replaced registration.

## Explicit payload loading

For a byte source outside the mailbox, call:

```text
source signum length address incoming.receive
```

It validates and copies the payload and updates the two metadata parameters. It
does **not** invoke `.received` or release a mailbox entry. Automatic mailbox
reception should use `signal-run`, which owns cleanup and callback ordering.
The dispatcher uses the built-in checked load operation, not an application
override of `.receive`.

## Metadata and interoperability

`.meta` describes only the packed fields. `.constructor` includes the payload
definition, type name and instance name; `struct-from` recreates that layout and
a zeroed instance. These do **not** serialize additional members, their values,
method bodies or receiver registrations. Recreate local declarations and methods
separately, before constructing instances that need their storage.

The packed format remains compatible with J4. See
[Packed Structures and K4–J4 Interoperability](Packed-Structures-and-K4–J4-Interoperability)
for explicit metadata and payload exchange. Those examples do not implement
automatic metadata discovery.

The automatic receiver described here requires a schema already known locally.
Requesting metadata from an unknown sender, waiting for it, and retaining or
retransmitting the original payload are future work. An unregistered signal is
currently discarded; it does not trigger a metadata request.

## Dictionary storage

Methods are shared; instances do not allocate an eager copy of every method entry.
Explicit `addr`/`lookup` references allocate reusable receiver-bound handles.
Compiled struct calls use revision-aware lookup to support method redefinition
and `forget`. Payloads, extra state, compiled methods and registrations all consume
the bounded dictionary arena; sharing methods does not make them allocation-free.
