# random

Generate a random number in the range 0..<maxint>

<maxint> = 2^32 = 4,294,967,296 on 32 bit implementations.   
<maxint> = 2^64 = 18,446,744,073,709,551,616 on 64 bit implementations.   

_nb. There is no random seed word, random numbers are seeded from a suitably entropic source on startup._

### Stack Notation

` -> <random>`   

### Example:

`>: .r . 10 emit ;`   
`>random .r`   
`1106944528538719460`   
`>random .r`   
`1601881918649961954`   
`>`   

Shows generation of consequtive random numbers on stack. To get random numbers in a range 0..m, take the modulus after division by m+1 thus:    

`>random 10 % .r`   
`0`   
`>random 10 % .r`   
`4`   
`>random 10 % .r`   
`1`   

etc. To generate a random number between p and q (exclusive), try a word definition like:

`>(* Create p, q as upper and lower bounds for generator *)`   
`>-10 p store`   
`>10 q store`   
`>(* rrange generates a random number between p and q *)`   
`>: rrange random q fetch p fetch - % p fetch + ;`   
`>rrange .`   
`6>rrange .`   
`6>rrange .`   
`-3>`   
`>(* 20randoms calls rrange 20 times and prints the output *)`   
`>: 20randoms 20 0 do rrange . 10 emit loop ;`   
`>20randoms`    
`3`   
`2`   
`2`   
`-2`   
`5`   
`-10`   
`9`   
`4`   
`0`   
`6`   
`-10`   
`5`   
`-10`   
`2`   
`2`   
`0`   
`3`   
`-10`   
`-2`   
`3`   
`>`   

### See also:

[`impl`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-impl).   
[`store`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-store).   
[`fetch`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-fetch).   
[ `do`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-do)   
