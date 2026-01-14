# -

`-` - Subtract two values on stack and return to stack

### Stack Notation

`n1 n2 -> (n1-n2)`

### Example:

`>5 10 - .r`   
`-5`   
`>10 5 - .r`   
`5`   

Values 5 and 10 are put on stack, `-` is executed and -5 is pushed. `.` then  prints the top of stack. When the operands are reversed, 10-5 is pushed as expected.

### See also:

[`.` (print)](https://github.com/boredowl-public/K4/wiki/Word---(dot))    
[`+` add](https://github.com/boredowl-public/K4/wiki/Word--(plus))   
[`-` subtract](https://github.com/boredowl-public/K4/wiki/Word----(minus)).   
[`*` multiply](https://github.com/boredowl-public/K4/wiki/Word---(star)).   
[`/` divide](https://github.com/boredowl-public/K4/wiki/Word---(slash)).   
[`%` modulus](https://github.com/boredowl-public/K4/wiki/Word---(percent)).   
[`/%` divmod](https://github.com/boredowl-public/K4/wiki/Word---(slash)(percent)).   
