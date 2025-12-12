# Tokens, Constants and Strings

All parts of a K4 line are separated by a space and each part between spaces is called a token. Tokens are evaluated - firstly to see if they represent a constant (decimal or hexadecimal number, or character constant) and if not, to see if they are a “word”. Step-by-step a line is broken into tokens. Examples of tokens are:

| Token | Interpretation |
| ----- | ---------------|
1 | One is a decimal number, that is “pushed” directly onto the stack |
-7 | Negatives are also numbers
0x123 | 0x123 is a hexadecimal number, that is pushed directly onto the stack |
3.141529 | When floating point numbers are supported, this is treated as a floating point number and its IEEE754 representationis pushed on the stack | 
\+ | This is not a number, it is treated as a word |
\. | This also is not a number, it is also treated as a word |
stack | This is also a word
\." the quick brown fox" | This is a special case. Technically `."` is a word on its own. However its presence puts the tokeniser into string mode. Everything after the first space up to the last \" is treated as a [string](https://github.com/boredowl-public/K4/wiki/String-Handling) |

in the dictionary is followed. The word ‘.’ has a built in executable that is called. The function of the ‘dot’ executable is to remove a number from the stack and print it on the console. See that the print function does not automatically add a new-line so the ‘>’ prompt appears immediately after the ‘2’ output.   

### Tokenising:

0x[0..9A..F]*	- Treated as a hex number, un-signed only 
[-][0..9]*		- Treated as a decimal number, may be signed
[all_symbols]	- Treated as an identifier
\<char>		- The ASCII value for char

All tokens must be separated by a space, except in the case of <strings>.

### Comments

A line beginning with ‘#’ and ending at ‘\n’ is printed as a comment and no execution occurs.
Any tokens between ‘(*’ and ‘*)’ are treated as comment text, anywhere and over any number of lines.

### String Tokenising

The built-in word ‘.”’ triggers string tokenising so that all characters up to the next ‘“‘ are stored in the string buffer. If interpreting, the string buffer is simply printed. If compiling a string literal is created.

String tokenising allows for the escape sequences:
	\” - double quotes in string
	\n - newline in string
	\r - carriage return in string
	\\ - \ in string
	\<sp> - a \ followed by a space is a space.
		(Required if the first character in a string literal
		 is required to be a space)

A compiled string is called a string literal. Using ‘.’ on a string or string literal prints the string, not the address of the string. (Use ‘.x’ to see the address in hexadecimal, ‘.x’ does not print strings).  

When a token resolves as an identifier, the dictionary is consulted. If it is found, the identifier is treated as a word that can be executed. If it cannot be found, it is only acceptable as an anonymous identifier as the target word for compilation.  


