# .# (dot-hash)

Prints the OutputBuffer given a field width, leading/trailing character and left/right justification. Used for formatted printing.

To perform formatted printing you must redirect the output of a printing word (dot words) and which will print into the OutputBuffer. Redirection is turned on with the `red` word, and turns off immediately after the next printed output is complete.

Using the OutputBuffer as the source, `.#` reformats it. The <width> parameter provides the size of the target field. By making the width positive or negative, the output is left justified (+ve) or right justified (-ve). The <padding> character parameter wills excess space to the right or left in the field with that character.

The output is normally printed. However `.#` obeys redirection, so the output can be put into the output buffer if necessary (of course the original input will be overwritten).

### Stack Notation

`<padding> <width> -> `

### Example:

``   

### See also:

[Tokens, Numbers and Strings](https://github.com/boredowl-public/K4/wiki/Tokens).  
[`red` (redirection)](https://github.com/boredowl-public/K4/wiki/Word---red)
