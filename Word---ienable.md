# ienable

<bool> <vector> ienable - if the bool is true, the interrupt on <vector> is enabled otherwise it is disabled.

### Stack Notation

` <bool> <vector> -> `

### Example:

`>: surprise ." boo!\n" . ;`   
`>0 vector surprise`   
`>true 0 ienable`   
`>boo!`   
`boo!`   
`boo!`   
`boo!`   
`boo!`   
`false 0 ienable`   
`>`   

In the example, a simple word that prints `boo!` is created. It is attached to vector 0 which is the system tick vector. Then we enable interrupts for vector 0 and the system starts print `boo!` until we disable the interrupt.

### See also:

[`vector`](https://github.com/boredowl-public/K4/wiki/Word---vector).   
