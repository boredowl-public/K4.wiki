# now

If the top of stack is true, the UNIX Epoch time in milliseconds is pushed onto the stack.

If the top of stack is false, the UNIX Epoch time in seconds is pushed onto the stack.

### Stack Notation

`<bool> -> <time>`

### Example:

`>true now .`   
`1768937334880>`   
`>false now .`   
`1768937339>`   

### See also:

[Timekeeping in K4](https://github.com/boredowl-public/K4/wiki/Timekeeping-in-K4)   
[UNIX Epoch Time (Wikipedia)](https://en.wikipedia.org/wiki/Unix_time)   
[`now`](https://github.com/boredowl-public/K4/wiki/Word---now)   
[`daysec`](https://github.com/boredowl-public/K4/wiki/Word---daysec)   
[`epoch`](https://github.com/boredowl-public/K4/wiki/Word---epoch)   
