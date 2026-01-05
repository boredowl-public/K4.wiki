# ."

Directs the tokeniser to put all input into the StringBuffer until an un-escaped '"' is encountered. At the end of the string the StringBuffer address is pushed onto the stack.

* _There must be a space between the `."` and the first character of the string_
* _In order to include a `"` in the string it must be escaped: `\"`_
* _Other acceptable escapes are `\t` (tab), `\\` (backslash), `\r` (carriage-return), `\n` (new-line)_
* Only MAXSTR characters may occupy a string

### Stack Notation

` -> <StringBuffer>`

### Example:

`>." hello, world!"`   
`>stack`   
`0       [4344557293]=[0x102f4aeed]`   
`>$> stack`   
`1       [4344557293]=[0x102f4aeed]`   
`0       [4344557293]=[0x102f4aeed]`   
`>`       

`>." \ Space before.\tThen a tab\nWith a new line " .`   
` Space before.  Then a tab`   
`With a new line >`   
`>`   

`>." \t\\\tHello\rWorld\n" .`   
`World   \       Hello`   
`>`   

### See also:

[Tokens, Numbers and Strings](https://github.com/boredowl-public/K4/wiki/Tokens).  
[String Handling](https://github.com/boredowl-public/K4/wiki/String-Handling).  
[`$>`]([$>](https://github.com/boredowl-public/K4/wiki/Word---$(greater)).  
[`MAXSTR`](https://github.com/boredowl-public/K4/wiki/Word---MAXSTR).  