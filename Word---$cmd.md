# $cmd

Copies a line from the K4 command history to the StringBuffer. This could then be transferred to the BlockBuffer for storage or executed with `execbuffer` word.

### Stack Notation

`%stack%`

### Example:

`>1 2 + .`   
`3>`   
`>." A moment in history" .`   
`A moment in history>`   
`>$hist`   
`history: 2`   
`  2| 1 2 + .`   
`  1| ." A moment in history" .`   
`>1 $cmd`   
`>(* Show the contents of the StringBuffer: *)`   
`>$> .`   
`." A moment in history" .`   
`>(* Execute the contents of the StringBuffer *)`   
`>execbuffer`   
`A moment in history>`   

### See also:

[`$hist`](https://github.com/boredowl-public/K4/wiki/Word---$hist).   
[`execbuffer`](https://github.com/boredowl-public/K4/wiki/Word---execbuffer).   