# Uniprobe system words

Uniprobe adds the following target-specific words to the standard K4 dictionary. They are registered by `UniprobeInterface.cpp`; application programs should use the stack effects shown below.

`address`, `source-address`, `destination-address`, and `payload-address` are raw memory addresses. Invalid addresses can read or write arbitrary memory, so the words that use them are intended for trusted system code.

## General I/O and timing

| Word | Stack effect | Description |
| --- | --- | --- |
| `gpio` | `state output-number ->` | Reserved for setting a local output. The current Uniprobe implementation consumes both arguments but performs no I/O. |
| `delay` | `milliseconds ->` | Sleeps the current K4 task for approximately the requested time. The minimum delay is one ThreadX tick, and execution can be interrupted. A negative duration reports an execution error. |
| `spin` | `->` | Disables interrupts and spins the processor indefinitely. Because the processor no longer services the watchdog, the watchdog eventually resets and reboots the unit. |

## Frontend identity

| Word | Stack effect | Description |
| --- | --- | --- |
| `fe-sign` | `major minor -> success` | Writes the board-type major and minor values, together with a computed CRC, to the frontend identity EEPROM. Both values must be in `0..255`. The new identity takes effect after the board is rebooted. This word is used while the board is manufactured to set its board-type information and is not intended for general public use. *Jumper `J2` must be shorted while using `fe-sign`, and opened when the board is released from production.* |
| `fe-confirm` | `major minor -> matches` | Reads the frontend identity EEPROM immediately and returns true when it contains a validly signed board type matching `major` and `minor`; otherwise it returns false. Both values must be in `0..255`. No reboot is needed. |

## Persistent system options

These words use the backend-resident system-options record. The frontend override is a fallback: a valid identity read from the frontend EEPROM always takes priority.

| Word | Stack effect | Description |
| --- | --- | --- |
| [`system-option`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-system%E2%80%90option) | `major minor -> success` | Stores a persistent fallback frontend major/minor identity. Values must be in `0..255`; the change takes effect after reboot and preserves any stored logical-address override. |
| [`sysopt?`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-sysopt%3F) | `-> valid` | Prints the stored frontend and logical-address overrides and returns whether the record has valid magic and CRC values. |

## I²C

[I²C register access](I2C-register-access) lists `iic@8`, `iic@16`, `iic@16be`, `iic!8`, `iic!16` and `iic!16be`. Scalar reads also reuse the shared buffer.

Uniprobe uses `SERCOM3` for I²C. I²C addresses are masked to 10 bits.

`iicr` and `iicwr` return the address of a shared internal read buffer, not the received bytes packed into a K4 integer. Read individual bytes from that address with memory-access words such as `@c`. Use the buffer before the next read.

| Word | Stack effect | Description |
| --- | --- | --- |
| `iicw` | `i2c-address data byte-count -> success` | Writes `byte-count` bytes from the 32-bit `data` value, most-significant byte first, and returns true on success. `byte-count` must not exceed 4. A failed write returns false. |
| `iicr` | `i2c-address byte-count -> read-buffer-address` | Reads 1 to 16 bytes into the shared internal read buffer and returns its address. The first received byte is at `read-buffer-address`, the second at `read-buffer-address 1+`, and so on. A failed or timed-out transfer reports an execution error. |
| `iicwr` | `i2c-address write-data write-byte-count read-byte-count -> read-buffer-address` | Performs one combined write/read transaction and returns the address of the shared internal read buffer. `write-byte-count` must be 1 to 4 and `read-byte-count` must be 1 to 16. The least-significant `write-byte-count` bytes of `write-data` are sent in big-endian order. |
| `iibs` | `range ->` | Scans the I²C bus and prints the responding addresses. The high byte of `range` is the first address and the low byte is the last; for example, `0x0877 iibs` scans `0x08` through `0x77`. |

## Non-volatile EEPROM

These words access the Uniprobe's 24AA1025-compatible I²C EEPROM at address `0x57`.

| Word | Stack effect | Description |
| --- | --- | --- |
| `nvread` | `memory-address destination-address byte-count ->` | Copies `byte-count` bytes from EEPROM into memory. The EEPROM address is sent as a 16-bit big-endian value. A failed or timed-out transfer reports an execution error and clears the destination bytes. |
| `nvwrite` | `memory-address source-address byte-count ->` | Writes bytes from memory to EEPROM. A write must fit the implementation's 128-byte page buffer; callers must also observe EEPROM page boundaries. A failed or timed-out transfer reports an execution error. |

The higher-level K4 block words also use this EEPROM. Uniprobe block files use 1024-byte blocks.

## Probe serial-link placeholders

These words expose the current probe serial-link state. In this firmware the receive-side variables are not yet connected to a transport, and `slwrite` only stages data in an internal buffer.

| Word | Stack effect | Description |
| --- | --- | --- |
| `slcmd` | `-> command` | Returns the current serial-link command byte. The current firmware does not update it, so it remains zero. |
| `sldata` | `-> data` | Returns the current serial-link data value. The current firmware does not update it, so it remains zero. |
| `slwrite` | `data ->` | Stages the four bytes of `data`, least-significant byte first, in the serial-link send buffer. The current implementation does not transmit the staged bytes. |

## Encoder inputs

IN1/IN2 form encoder 1 and IN3/IN4 form encoder 2. Both counters use x4 quadrature decoding.

| Word | Stack effect | Description |
| --- | --- | --- |
| `encoder1` | `-> count` | Returns the signed x4 quadrature count for encoder 1 (IN1/IN2). |
| `encoder2` | `-> count` | Returns the signed x4 quadrature count for encoder 2 (IN3/IN4). |
| `reset-e1` | `->` | Resets the encoder 1 quadrature count to zero. |
| `reset-e2` | `->` | Resets the encoder 2 quadrature count to zero. |
| `dir1` | `-> a-leads-b` | Returns true when the most recent valid encoder 1 transition indicated that input A led input B. Before the first valid transition, it returns false. |
| `dir2` | `-> a-leads-b` | Returns true when the most recent valid encoder 2 transition indicated that input A led input B. Before the first valid transition, it returns false. |

## IN1 frequency measurement

Uniprobe provides two IN1 frequency measurements. `ifreq` is the filtered reciprocal-period measurement, updated every 10 ms. `freq` is a gated pulse-count measurement whose interval is controlled by `freq-period`.

| Word | Stack effect | Description |
| --- | --- | --- |
| `ifreq` | `-> millihertz` | Returns the filtered instantaneous IN1 frequency in millihertz. The filter decays toward zero when no valid frequency is available. |
| `ifilter` | `coefficient ->` | Sets the instantaneous-frequency IIR coefficient as an unsigned Q16 value from 0 to 65536. Zero holds the previous value; 65536 follows the newest sample. Values outside the valid range are ignored. |
| `freq` | `-> hertz` | Returns the gated IN1 frequency, rounded to the nearest whole hertz. The default measurement interval is 250 ms. |
| `freq-period` | `milliseconds ->` | Sets the gated frequency measurement interval and restarts the measurement. Values less than 1 select 1 ms; excessively large values are clamped to the timer's supported maximum. |
| `freq-timeout` | `milliseconds ->` | Sets the stopped-shaft timeout for IN1. When no rising edge arrives within the interval, frequency measurements become zero. Zero or a negative value disables the timeout; excessively large values are clamped. |

## APQ232 digital I/O and PWM

These words are installed only when the backend resolves an APQ232 frontend. PWM channel 0 is PA06 on TCC1. Channels 1 and 2 are PA00 and PA01 on TCC2; they have independent duty values but share a frequency.

| Word | Stack effect | Description |
| --- | --- | --- |
| [`wrio`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-wrio) | `state index ->` | Controls a backend output. Index 0 is the active-low `ADCRESET` signal; the supplied state is logical rather than electrical. |
| [`rdio`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-rdio) | `-> input-bits` | Returns backend inputs as logical asserted bits. Bit 0 is the active-low `ADCINT` input. |
| [`pwmset`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwmset) | `hertz -> success` | Sets all three PWM channels to one frequency. |
| [`pwm-freq`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwm%E2%80%90freq) | `channel hertz -> success` | Sets a channel's timer frequency; channels 1 and 2 necessarily change together. |
| [`pwm-per`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwm%E2%80%90per) | `channel -> period-count` | Returns the channel's current 16-bit timer period value. |
| [`pwm`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwm) | `channel counts -> success` | Sets a channel's duty compare count from zero through its current period. |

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

See [Signals](https://github.com/boredowl-public/K4/wiki/Signals) for packet routing, mailbox behaviour, examples, and the individual signal-word pages.
