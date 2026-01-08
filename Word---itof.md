# itof

<number> <scale> itof: pop integer off stack and push as double divided by 10^scale.

### Stack Notation

`<int> (int-scale> -> <float>`

### Example:

`>: fr 3 .f 10 emit ;`   
`>1.23 10 itof fr`  
`1.23e-10`  
`>12.3 1 itof fr`  
`1.23`  
`>1.23 1 itof fr`  
`0.123`  
`>1.23 0 itof fr`  
`1.23`  
`>`   

In each example, the first number pushed is divided by the second raised to the power of 10 (for scaling) and a floating point number pushed. Note that both arguments on the stack are integers.

### See also: