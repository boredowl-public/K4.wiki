# nan

<float> nan: test if the floating point number on the top of the stack is not-a-number (NaN).

NaN is produced by:
* Division by zero
* Square root of negative numbers
* String parsing failures when converting floating point numbers
* taking logarithm of negative numbers
etc.    

Since K4 does not have an exception mechanism for these cases it is necessary to test results for NaN where appropriate.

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