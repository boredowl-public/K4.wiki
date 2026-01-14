# interrupt

Given an interrupt vector number, this word simulates the firing of the interrupt. The interrupt must be vectored and enabled to have any effect.

### Stack Notation

` <n> -> `

### Example:

`(* create and test a word we can vector to: *)`   
`>: surprise ." boo!\n" . ;`   
`>surprise`   
`boo!`  
`(* Set interrupt 2 to vector to our surprise when it is fired *)`   
`>2 vector surprise`   
`>2 interrupt`   
`(* Nothing happened: the interrupt was not enabled. Let's enable it. *)`   
`>true 2 ienable`   
`>2 interrupt`   
`boo!`   
`>`   


### See also:

[`vector`](https://github.com/boredowl-public/K4/wiki/Word---vector).   
[`ienable`](https://github.com/boredowl-public/K4/wiki/Word---ienable).   
