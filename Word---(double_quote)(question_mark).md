# "?

Given an address on the stack, this word pushes true if that address would be treated as a String by words such as '.'. The definition of what would be a String can be found at [String Handling](https://github.com/boredowl-public/K4/wiki/String-Handling).   

### Stack Notation

` <addr> -> <bool> `

### Example:

`>: isstr "? .? 10 emit ;`   
`>$> isstr`   
`true`   
`>1 isstr`   
`false`   
`>blk& isstr`   
`true`   
`>." Hello" constant hi`   
`>hi isstr`   
`true`   
`>1 constant one `   
`>one isstr`   
`false`   
`>variable s`   
`>s isstr`   
`false`   
`>(* change s to a string *)`   
`>addr s 1 flags`   
`>s isstr`   
`true`   
`>`   

### See also:

[`.?` - print as a boolean](https://github.com/boredowl-public/K4/wiki/Word---(dot)(question_mark))   
[`variable` - define a variable](https://github.com/boredowl-public/K4/wiki/Word---variable)   
[`constant` - define a constant](https://github.com/boredowl-public/K4/wiki/Word---constant)   
[`addr` - get the address of a word](https://github.com/boredowl-public/K4/wiki/Word---addr)    
[`flags` - set the flags of a word](https://github.com/boredowl-public/K4/wiki/Word---flags)   
