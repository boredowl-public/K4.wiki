# ftoi

<float> <scale> ftoi: pop double off stack, multiply by 10^scale and push integer part.

### Stack Notation

`f1 i1 -> i2`

f1 - float argument
i1 - integer scale
i2 - integer result

### Example:

`>1.2345 3 ftoi .`   
`1234>`   
`>1.2345 4 ftoi .`   
`12345>`   
`>1.2345 2 ftoi .`   
`123>`   

Each line demonstrates how the floating point value 1.2345 is converted to integers with scale values of 2 (x100), 3 (x1000) and 4 (x10000).

`ftoi` does not perform rounding. Consider the following expressions:    

`>1.2 0 ftoi .`   
`1>1.5 0 ftoi .`   
`1>1.5 0.5 0 ftoi .`   
`0>1.5 0.5 f+ 0 ftoi .`   
`2>1.2 0.5 f+ 0 ftoi .`   
`1>`  

The value 1.2 converted to an integer with no scaling (10^0 = 1) is just 1. Then the value 1.5 is treated the same way and get the same result as it does not round up. To achieve rounding, add 0.5 to each value before conversion and the number will be rounded as expected.

### See also:
[Floating point numbers](https://github.com/boredowl-public/K4/wiki/Floating-point-numbers)   
