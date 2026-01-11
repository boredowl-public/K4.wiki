# $hist

Prints the history of K4 lines issued. History is printed with the oldest lines first, having the highest history index.

### Stack Notation

` -> `

### Example:

`>$hist`  
`history: 31`  
` 31| : ps4b red . \  -4 .* \| emit ;`  
` 30| : memcpy 3 0 {`  
` 29|    1 () . ." \ Bytes to copy\n" .`  
` 28|    3 () .x ." = Source Address\n" .`  
` 27|    2 () .x ." = Destination Address\n" .`  
` 26|    1 () 0 do`  
` 25|            3 () I ]c @c`  
` 24|            2 () I ]c !c`  
` 23|    loop`  
` 22|    2 () 1 () +`  
` 21| 1 ->} ;`  
` 20| : memfill 3 0 {`  
` 19|    1 () . ." \ Bytes to fill\n" .`  
` 18|    2 () emit ." char to fill\n" .`  
` 17|    3 () .x ." \ Destination Address\n" .`  
` 16|    1 () 0 do`  
` 15|            2 () 3 () I ]c !c`  
` 14|    loop } ;`  
` 13| : bll blksz swap drop ; (* block line len *)`  
` 12| : bla blk& swap bll * ]c ; (* block line address *)`  
` 11| : blkpr blksz / 0 do`  
` 10|    I ps4b`  
`  9|    bll 0 do`  
`  8|            J bla I ]c @c emit`  
`  7|    loop`  
`  6|    10 emit`  
`  5| loop ;`  
`  4| : htob 2 0 {`  
`  3| } ;  2| } ;  1| blkpr`  
`>`   

_This is only a sample history from an arbitrary session_

The number at the left of each line (before the `|` symbol) is the 'history index' and is used by the 'cmd$' word to copy that line of command history to the StringBuffer.

### See also:

[$cmd](https://github.com/boredowl-public/K4/wiki/Word---$cmd).   
