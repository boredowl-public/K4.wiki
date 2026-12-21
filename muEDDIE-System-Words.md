# μEDDIE system words

μEDDIE adds the following target-specific words to the standard K4 dictionary. They are registered by `uEDDIEInterface.cpp`; application programs should use the stack effects shown below.

`addr` and `payload-addr` are raw memory addresses. Invalid addresses can read or write arbitrary memory, so these words are intended for trusted system code.

## General I/O and timing

| Word | Stack effect | Description |
| --- | --- | --- |
| `wrio` | `state address ->` | Reserved for writing a local digital-I/O bit. The μEDDIE implementation currently consumes both arguments but performs no I/O. |
| `rdio` | `-> value` | Reserved for reading local digital I/O. The μEDDIE implementation currently returns zero. |
| `delay` | `milliseconds ->` | Sleeps the current K4 task for approximately the requested time. The minimum delay is one ThreadX tick, and execution can be interrupted. Use a non-negative duration. |

## I²C

[I²C register access](I2C-register-access) lists `iic@8`, `iic@16`, `iic@16be`, `iic!8`, `iic!16` and `iic!16be`. Scalar reads also reuse the shared buffer.

μEDDIE uses its secondary I²C peripheral (`SERCOM2`). I²C addresses are masked to 10 bits.

| Word | Stack effect | Description |
| --- | --- | --- |
| `iicw` | `i2c-address data byte-count -> success` | Writes `byte-count` bytes from the 32-bit `data` value, most-significant byte first, and returns a K4 boolean. `byte-count` must be in the range 1–4. |
| `iicr` | `i2c-address byte-count -> buffer-address` | Reads up to 16 bytes into a shared internal buffer and returns its address. A later `iicr` overwrites that buffer. |
| `iicwr` | `i2c-address write-data write-byte-count read-byte-count -> buffer-address` | Performs one combined write/read transaction. The write count must be in the range 1–4 and the read count in the range 1–16. The least-significant `write-byte-count` bytes of `write-data` are sent in big-endian order. Received bytes are stored in the shared internal buffer; a later `iicr` or `iicwr` overwrites it. |
| `iibs` | `range ->` | Scans the I²C bus and prints the responding addresses. The high byte of `range` is the first address and the low byte is the last; for example, `0x0877 iibs` scans `0x08` through `0x77`. |

## Non-volatile flash

These words access the μEDDIE AT25SF081 serial flash directly.

| Word | Stack effect | Description |
| --- | --- | --- |
| `nvread` | `flash-address destination-address byte-count ->` | Copies a positive number of bytes from flash into memory. Reports an execution error if the length is not positive or the device read fails. |
| `nvwrite` | `flash-address source-address byte-count ->` | Programs a positive number of bytes from memory to flash. A call is limited to one flash page (`QF_PAGE_SIZE`) and does not erase the destination first. |
| `nverase` | `flash-address ->` | Erases the flash sector containing the supplied address. |

The higher-level K4 block words also use this flash: μEDDIE's block buffer and flash sectors are 4096 bytes, and the block number selects a sector.

## Logical-unit identity

| Word | Stack effect | Description |
| --- | --- | --- |
| `lu-address` | `logical-address descriptor-string ->` | Sets this unit's 16-bit logical address and descriptor. The address must be in `0..65535`, and the descriptor must fit in the target's fixed descriptor buffer. |
| `lu>` | `-> logical-address` | Returns this unit's current logical address. |
| `lu$` | `-> descriptor-string` | Copies this unit's descriptor into the K4 system string buffer and returns that string. As with other system-buffer strings, a later buffer operation may replace it. |

## Application signals

| Word | Stack effect | Description |
| --- | --- | --- |
| `signal` | `signal-number length payload-address ->` | Broadcasts an application signal. A zero-length signal may use address zero. |
| `tsignal` | `destination signal-number length payload-address ->` | Sends an application signal to a 16-bit logical address. `0xfffe` denotes the host and `0xffff` is broadcast. |
| `signal?` | `-> pending` | Returns true when the application-signal mailbox is non-empty. |
| `signal@` | `-> source signal-number length payload-address` | Claims and returns the oldest mailbox entry without consuming it. The payload address remains valid only until `signal-`. |
| `signal-` | `->` | Consumes the entry most recently claimed by `signal@`. It is an error to call this without a claimed signal. |
| `cansignal` | `channel signal-number length payload-address -> success` | Sends a K4 signal through the CAN transport, which fragments it into CAN-FD frames when required. Channel and signal number must fit in 16 bits. Unlike `signal`, this word returns a K4 boolean. |

See [Signals](https://github.com/boredowl-public/K4/wiki/Signals) for packet routing, mailbox behaviour, examples, and the individual signal-word pages.

## K4net discovery

`k4net-enum` broadcasts an identity request, waits about one second for responses, and builds an in-memory linked list of discovered devices. It also registers one executable word for each device, named `/-` followed by the first word of its descriptor (truncated to fit a K4 identifier). Executing a device word returns its device handle.

| Word | Stack effect | Description |
| --- | --- | --- |
| `k4net-enum` | `->` | Enumerates the directly connected hub and responding K4net devices, then prints the number found. |
| `k4net` | `-> device-or-zero` | Returns the head of the discovered-device list, or zero when the list is empty. |
| `k4net/` | `device -> device logical-address` | Preserves a device handle and appends its 16-bit logical address. |
| `k4net$` | `device -> descriptor-string device` | Copies the descriptor into the K4 system string buffer, then returns the device handle on top of it. |
| `k4net?` | `device -> device present` | Preserves a device handle and appends whether it responded to the most recent enumeration. |
| `>k4net` | `device -> previous-device-or-zero` | Advances to the previous entry in the linked list. |

A typical traversal is:

```
k4net-enum
k4net
begin
    dup
while
    k4net/ .d
    dup k4net$ drop .s
    >k4net
repeat
drop
```

Device handles point into the K4 dictionary. Treat them as opaque values and pass only handles returned by these words or by an automatically registered `/-name` word.
