# time?

Report whether timekeeping support is included in the current K4 implementation.

The result is true when the optional timekeeping words have been compiled into K4 and false when they have not.

### Stack Notation

`time? -> <available?>`

### Example

`time? .`

This prints the K4 boolean that describes the current implementation. It can also be used to conditionally load code which depends on timekeeping.

### Notes

`time?` itself is always available. A true result reports that the timekeeping feature was included; it does not guarantee that every platform-specific time operation has identical capabilities. Consult the documentation for the particular K4 implementation.

### See also

[Timekeeping in K4](https://github.com/boredowl-public/K4/wiki/Timekeeping-in-K4), [`now`](https://github.com/boredowl-public/K4/wiki/Word---now), [`daysec`](https://github.com/boredowl-public/K4/wiki/Word---daysec), [`epoch`](https://github.com/boredowl-public/K4/wiki/Word---epoch)
