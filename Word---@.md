# @

`<word> @` - fetch the value in the parameter field of the named word and push it on the stack. `@` is an alias for `fetch`.

### Stack Notation

`<word> -> <value>`

### Example:

`>variable secret`     
`>123 secret store`     
`>secret @ .`     
`123>`  

The example shows the creation of a variable `secret`. We store 123 into the secret variable, then fetch its value back and print it.

### See also:

[`fetch`](https://github.com/boredowl-public/K4/wiki/Word---fetch)   
[Variables]()   
