# now

Push the current Unix epoch time reported by the host system.

If the top of stack is true, the time is returned in milliseconds. If it is false, the time is returned in seconds.

### Stack Notation

`<milliseconds?> now -> <time>`

### Example

`>true now .`   
`1768937334880>`   
`>false now .`   
`1768937339>`   

The actual values depend on the system clock at the time the commands are executed.

### Notes

`now` is present only when timekeeping support is included in the particular K4 implementation. Use [`time?`](https://github.com/boredowl-public/K4/wiki/Word---time(question_mark)) before relying on it in portable K4 code.

The range available for the returned value depends on the implementation's integer width. Current epoch milliseconds require a 64-bit K4 integer; consult the documentation for the target system.

### See also

[Timekeeping in K4](https://github.com/boredowl-public/K4/wiki/Timekeeping-in-K4)   
[UNIX Epoch Time (Wikipedia)](https://en.wikipedia.org/wiki/Unix_time)   
[`daysec`](https://github.com/boredowl-public/K4/wiki/Word---daysec)   
[`epoch`](https://github.com/boredowl-public/K4/wiki/Word---epoch)   
