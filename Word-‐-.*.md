# .* (dot-star)

Prints the OutputBuffer given a field width, leading/trailing character and left/right justification. Used for formatted printing.

To perform formatted printing you must redirect the output of a printing word (dot words) and which will print into the OutputBuffer. Redirection is turned on with the `red` word, and turns off immediately after the next printed output is complete.

Using the OutputBuffer as the source, `.#` reformats it. The <width> parameter provides the size of the target field. By making the width positive or negative, the output is left justified (+ve) or right justified (-ve). The <padding> character parameter fills excess space to the right or left in the field with that character.

The output is normally printed. However `.#` obeys redirection, so the output can be put into the output buffer if necessary (of course the original input will be overwritten).

### Stack Notation

`<padding> <width> -> `

### Examples:

### 1

`>(* Print pi into the OutputBuffer using red *)`   
>red fpi 17 .f`   
`>(* Print the OutputBuffer using *> *) `   
`>*> .`   
>(* Print the OutputBuffer formatted left filling with '+' *)`   
>\+ 25 .*`   
3.1415926535897931+++++++>` 

### 2  

>>(* Print pi into the OutputBuffer using red *)`   
`>red fpi 17 .f`   
`3.1415926535897931>`   
`>(* Print the OutputBuffer in a 25 char field formatted right filling with '_' *)`   
`>\_ -25 .*`   
`_______3.1415926535897931>`   
`>`   

### 3

`>(* Define a word to print a 0 padded decimal in a 4 char field on the right *)`   
`>: p04r red .   `   
`|       \0 -4 .*`   
`|;`   
`>3 p04r`   
`0003>332 p04r`   
`0332>1234 p04r`   
`1234>12345 p04r`   
`2345>`   

_Notice in this example how 12345 is truncated. Also note that the character constant for '0' is represented as '\0' since '\' preceeds all single char constants as-is. This may seem confusing if you are used to octal constants in C such that '\0' is zero._

### 4

`>(* String Examples *)`   
`>." Han Solo" constant Han`   
`>Han .`   
`Han Solo>`   
`>Han red .`   
`>(* Our hero is now in the OutputBuffer. Print him to the left of the`   
`>   star field *)`   
`>\* 25 .*`   
`Han Solo*****************>`   
`>`   
`>(* or on the right ... *)`   
`>\* -25 .*`   
`*****************Han Solo>`   
`>`   

### See also:

[Tokens, Numbers and Strings](https://github.com/boredowl-public/K4/wiki/Tokens).  
[`red` (redirection)](https://github.com/boredowl-public/K4/wiki/Word---red).   
[`*>` (OutputBuffer Address)](https://github.com/boredowl-public/K4/wiki/Word---*(greater))

