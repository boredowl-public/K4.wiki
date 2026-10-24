# Structs in J4

A J4 struct combines a packed binary payload with class methods and optional per-instance state. The packed bytes can be sent to K4 without converting each field. Local parameters and private fields can track reception, calibration or display state without changing the wire format.

See also [J4 objects](J4-Objects), [K4 structs](K4-Structs) and [K4–J4 interoperability](Packed-Structures-and-K4–J4-Interoperability).

## Define a layout and create instances

```forth
." rpm:u16,temp:i16,gain:f32,points:f32*2,state:u8" struct Status
Status tx
Status rx
1500 tx.rpm!
-30 tx.temp!
1.5 tx.gain!
2.25 1 tx.points[!]
255 tx.state!
```

`Status` is the class; `tx` and `rx` have separate, initially zero-filled payloads. Definitions and instance creation run at the top level, not inside compiled words. Methods operating on existing instances can be compiled normally.

| Type | Bytes | Representation |
| --- | ---: | --- |
| `i8`, `u8` | 1 | Signed / unsigned integer |
| `i16`, `u16` | 2 | Signed / unsigned integer |
| `i24`, `u24` | 3 | Signed / unsigned integer |
| `i32`, `u32` | 4 | Signed / unsigned integer |
| `f32` | 4 | IEEE-754 binary32 |

Fields are consecutive, in declaration order, with no alignment padding. Multibyte values are little-endian. `*n` declares a fixed array of positive length; indices start at zero. There are no nested structs or variable-length fields in this layout grammar.

The example occupies 17 bytes: rpm at offset 0, temp at 2, gain at 4, points at 8 and state at 16. J4 calculations use its normal numbers; storing an `f32` rounds to binary32. Integer stores require finite integral values but do not check the declared type's range: use values within that range rather than relying on narrowing. Array indices must be integral and within bounds.

Field names start with a letter or underscore, followed by letters, digits, underscores or hyphens. Scalar names can be at most 12 characters, array names 10, so their generated selectors fit the current limit. Names must be unique; `bytes`, `size`, `copy`, `meta` and `constructor` are reserved. Class names have a 14-character limit. A J4 layout can occupy at most 65,536 bytes; this is an allocation limit, not a guarantee that the transport can send that payload size.

## Access and copying

| Expression | Stack effect | Meaning |
| --- | --- | --- |
| `tx.rpm` | `( -- value )` | Read a scalar |
| `tx.rpm!` | `( value -- )` | Write a scalar |
| `tx.points[]` | `( index -- value )` | Read an array element |
| `tx.points[!]` | `( value index -- )` | Write an array element |
| `tx` or `tx.bytes` | `( -- struct )` | Push the struct value, sharing its storage |
| `tx.size` | `( -- bytes )` | Packed byte count |
| `tx.meta` | `( -- string )` | Original field-definition string |
| `tx.constructor` | `( -- string )` | Constructor metadata |
| `rx.copy!` | `( source-struct -- )` | Copy packed bytes into rx |

```forth
tx.bytes rx.copy!
rx.rpm .
1 rx.points[] .
```

This prints 1500 and 2.25. `copy!` requires equal packed sizes, but does not compare field names or types. It copies payload bytes only, not local members. Pushing `tx` or `tx.bytes` does not itself create a snapshot. J4 `.bytes` is a typed struct value, not a K4 memory address or a byte-array object.

## Add methods, parameters and private fields

A struct is also a class. Declare local members before creating the instances that need them. Local state is separate from packed fields and is excluded from `.size`, `.bytes`, `.copy!` and transmission.

```forth
." temp:i16" struct Reading
0 parameter Reading.offset
Reading.hits field
: Reading.init 0 _.hits ! ;
: Reading.adjusted _.temp _.offset + ;
: Reading.note _.hits @ 1 + _.hits ! ;
: Reading.count _.hits @ ;
Reading first
Reading second
first.init
second.init
20 first.temp!
2 first.offset.set
first.note
first.adjusted .
first.count .
second.count .
```

This prints 22, 1 and 0. `_.temp` selects a packed field on the current receiver; `_.offset` reads its public parameter; `_.hits` accesses its private variable cell. Parameters use `.set`, private fields use `@` and `!`, and packed fields use their generated `!` setters. Class methods are shared and execute with the instance as receiver. Private fields cannot be accessed directly from outside a method. They begin unassigned, so initialize them before reading; `Reading.init` does that here. Packed payload bytes, in contrast, start at zero.

Unlike an ordinary J4 class's colon-defined constructor, the struct constructor allocates a zero-filled payload and local members; it does not run a user constructor body. Define an explicit initialization method if needed and call it after creating the instance. Use distinct names for packed fields, local members and methods.

## Worked example: automatic reception of a K4 payload

The receiving layout is known in advance. Run this setup in J4, in a session where `Telemetry` and `reading` have not already been defined:

```forth
." temp:i16,gain:f32" struct Telemetry
0 parameter Telemetry.source
0 parameter Telemetry.signum
0 parameter Telemetry.count
Telemetry.last field
: Telemetry.received
  _.count 1 + _.count.set
  _.temp _.last !
;
: Telemetry.lasttemp _.last @ ;
Telemetry reading
0x210 reading signal-bind
```

When application signal `0x210` arrives, J4:

1. Checks that its payload is exactly six bytes.
2. Copies those bytes into `reading`.
3. Sets `reading.source` and `reading.signum`.
4. Calls `reading.received` with `reading` as the receiver.

For a payload containing temp = -30 and gain = 1.5, the bytes are `E2 FF 00 00 C0 3F`. After one such signal:

```forth
reading.temp .
reading.gain .
reading.count .
reading.lasttemp .
reading.source .
reading.signum .
```

These return -30, 1.5, 1, -30, the sender's logical unit, and 528 (`0x210`). Unrouted signals use source LU 1; routed signals use the source LU from the routing envelope, and the envelope is removed before checking the payload size.

A matching K4 sender, on a device whose application signals are routed to this KAT session, is:

```forth
." temp:i16,gain:f32" struct Telemetry
Telemetry tx
-30 tx.temp!
1.5 tx.gain!
0x210 tx.size tx.bytes signal
```

Routing and the active connection must already be configured. The receiver binding does not configure hardware routing. In J4, sending the same layout instead uses `0x210 reading signal`: J4 obtains the packed bytes from the struct object.

To stop automatic delivery:

```forth
0x210 signal-unbind
```

### Binding rules

`signal-bind` takes `( signum receiver -- )`. Use the instance value as above, or a word reference such as `0x210 ' reading signal-bind`. The receiver must be a live named struct instance, with allocated **parameters** named `source` and `signum`, and a colon-defined `.received` method. Declare those parameters before constructing it. A private field of the same name does not satisfy the requirement.

There is one struct receiver per signal number. Rebinding replaces that receiver. `signal-unbind` removes only the struct binding; separately attached handlers remain. Unbinding a number with no binding is harmless. Signal numbers must be integral and in 0–65535. Forgetting an instance causes its registration to be removed when next dispatched.

A wrong-size payload is rejected before changing the payload or source/signum parameters, and `.received` is not called. An error inside `.received` happens after the copy; there is no rollback of that copy or earlier method effects. Keep `.received` stack-balanced, normally `( -- )`, so repeated signals do not accumulate values on the execution stack.

J4 dispatches through its existing signal handlers; it does not require K4's `signal-run` polling word. Binding is by signal number, not sender. If several senders use the same number, they share this receiver; inspect `.source` in the method if needed.

## Manual reception and metadata

Within an ordinary signal handler, `reading payload>struct` copies the current payload into an equal-sized struct. It does not set source/signum or call `.received`. `payload>string` copies the current payload as UTF-8 text.

`reading.constructor` produces:

```text
." temp:i16,gain:f32" struct Telemetry Telemetry reading
```

`struct-from` consumes such a string and creates a zero-filled class/instance pair in a dictionary where those names are available. It validates the restricted constructor grammar, not arbitrary code. It does not restore payload values, local declarations, methods or bindings.

**Run `struct-from` at the top level. It is rejected inside a compiled word, including a colon-defined metadata handler.** A metadata handler can retain the string in an existing parameter for later top-level processing. Repeating the constructor with existing names fails; it does not update an existing schema. For static-schema reception, define the layout and all required local members explicitly before creating and binding the instance.

There is no automatic request to a sender for missing metadata. Metadata exchange and scheduling its processing remain application responsibilities.

## Validation

The packed-layout and struct-signal regressions and the J4 examples on this page were checked against the current KAT source in a headless runtime. Signal reception was exercised with injected direct and routed signals. This does not constitute a physical K4net transport test.
