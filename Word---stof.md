# stof

<string> stof: convert the string to a double and push. If the string cannot be parsed to a float, the floating constant 'Nan' is pushed.

### Stack Notation

`<string> -> <float>`

### Example:

`>." 1.23e45" stof fr`   
`1.23e+45`   
`>." -7.89" stof fr`   
`-7.89`   
`>." Not a number" stof fr`   
`nan`   
`>`   

### See also:

[`nan`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-nan).   
