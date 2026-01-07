# fsqrt

<float> fsqrt: take the square root of the TOS and push the result. If the square root of a negative number is attempted, 'NaN' will be pushed on the stack.

### Stack Notation

`<float> -> <float>`

### Example:

`>25.0 fsqrt fr`   
`5`   
`>60.0 fsqrt fr`   
`7.75`   
`>-1 fsqrt fr`   
`nan`   
`>`   

### See also: