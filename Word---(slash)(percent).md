# /%

Take the dividend and modulus (remainder after division) of two values on top of stack and push result

### Stack Notation

`<p> <q> -> <p%q> <p/q>`

### Example:

`>10 5 % .r`  
`0`  
`>10 3 % .r`  
`1`  
`>10 5 /% .r .r`  
`0`  
`2`  
`>10 3 /% .r .r`  
`1`  
`3`  
`>`  

See that:    
* 10/5 has remainder 0.   
* 10/3 has remainder 1.    
* 10/5 is 2 remainder 0 using `/%`.   
* 10/3 is 3 remainder 1 using `/%`.   

### See also:

[`+` add](https://github.com/boredowl-public/K4/wiki/Word--(plus))   
[`-` subtract](https://github.com/boredowl-public/K4/wiki/Word----(minus)).   
[`*` multiply](https://github.com/boredowl-public/K4/wiki/Word---(star)).   
[`/` divide](https://github.com/boredowl-public/K4/wiki/Word---(slash)).   
[`%` modulus](https://github.com/boredowl-public/K4/wiki/Word---(percent)).   
[`/%` divmod](https://github.com/boredowl-public/K4/wiki/Word---(slash)(percent)).   
