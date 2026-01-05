# ."

Directs the tokeniser to put all input into the StringBuffer until an un-escaped '"' is encountered. At the end of the string the StringBuffer address is pushed onto the stack.

* _There must be a space between the `."` and the first character of the string_
* _In order to include a `"` in the string it must be escaped: `\"`_
* _Other acceptable escapes are `\t` (tab), `\\` (backslash), `\r` (carriage-return), `\n` (new-line)_
* Only MAXSTR characters may occupy a string

### Stack Notation

` -> <StringBuffer>`

### Example:

Put "hello, world" onto the stack. See that the address `0x102f4aeed` is stored on the stack. By using the word `$>` we can explicitly push the StringBuffer address on the stack and see that it is the same as the one left there by the string operator:    

`>." hello, world!"`   
`>stack`   
`0       [4344557293]=[0x102f4aeed]`   
`>$> stack`   
`1       [4344557293]=[0x102f4aeed]`   
`0       [4344557293]=[0x102f4aeed]`   
`>`       

This example shows a string that uses an escape to put a leading space on the string, and then makes use of the tab (\t) and newline (\n) escaped characters:

`>." \ Space before.\tThen a tab\nWith a new line " .`   
` Space before.  Then a tab`   
`With a new line >`   
`>`   

The final example uses a tab to place a \ then another tab to 'Hello'. Then a carriage return (\r) puts the cursor at the beginning of the line and 'World' is emitted:

`>." \t\\\tHello\rWorld\n" .`   
`World   \       Hello`   
`>`   

### See also:

[Tokens, Numbers and Strings](https://github.com/boredowl-public/K4/wiki/Tokens).  
[String Handling](https://github.com/boredowl-public/K4/wiki/String-Handling).  
[`$>`](https://github.com/boredowl-public/K4/wiki/Word---$(greater)).  
[`MAXSTR`](https://github.com/boredowl-public/K4/wiki/Word---MAXSTR).  