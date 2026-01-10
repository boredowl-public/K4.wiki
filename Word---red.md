# red

Redirect the next printed output to the OutputBuffer.

_The OutputBuffer is a special buffer space provided just for the redirect operation. No other builtin words write here_
_The OutputBuffer can be printed by retrieving its address with the `#>` word or using the `.#` print words_

Redirect operations are used to capture output for sending to the Block buffers (permanent storage) and formatted printing.

### Stack Notation

` -> `

### Example:

`>(* Each example shows how each print can be redirected to the `   
`>   OutputBuffer. The OutputBuffer is printed using the expression`   
`>   '*> .' that we have compiled into the word 'pob' *)   `    
`>: pob *> . 10 emit ;`   
`>." String printed" red . pob`   
`String printed`   
`>1234 red . pob`   
`1234`   
`>5.678 red 17 .f pob`   
`5.6779999999999999`   
`>true red .? pob`   
`true`   
`>0x01 red .x pob`   
`0x0000000000000001`   
`>`   

### See also:

([System Buffers](https://github.com/boredowl-public/K4/wiki/System-Buffers).    
[`#>`](https://github.com/boredowl-public/K4/wiki/Word---#(greater)).   
