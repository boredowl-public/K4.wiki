# $variable

`$variable <named>` - Creates a variable as named. A variable is a word that can store one or more numbers or strings. Use `allotn` and `allotc` to create arrays of values. Effectively, a new word with the identifier <named> is created and the value is stored in the parameter field of the word.

### Stack Notation

`<name> -> (address-of-created-word)`

### Example:

`>: varname ." something" ;`   
`>varname $variable`   
`>varname lookup '' fetch .`   
`0>`   
`>100 varname lookup '' store`   
`>varname lookup '' fetch .`   
`100>`   

A new variable named 'range' is created. The value 100 is put on the stack. By invoking the word 'range', its parameter address is pushed onto the stack. Then the word 'store' uses the value and the address to store 100 in the variable.

### See also:

[`fetch`](https://github.com/boredowl-public/K4/wiki/Word---fetch)    
[`store`](https://github.com/boredowl-public/K4/wiki/Word---store)     
[`''`](https://github.com/boredowl-public/K4/wiki/Word-'')    
[`lookup`](https://github.com/boredowl-public/K4/wiki/Word---lookup)   
`Strings`
