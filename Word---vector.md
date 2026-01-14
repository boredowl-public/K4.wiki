# vector

<vector> vector <word> - Attaches a word to an interrupt vector.

_Only one word may attach to a vector at a time_

### Stack Notation

`%stack%`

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

[`ienable`]([ienable](https://github.com/boredowl-public/K4/wiki/Word---ienable).   