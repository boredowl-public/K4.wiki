Boolean (True/False) values in K4 are represented by two integers:    

`>true .xr`   
`0xffffffffffffffff`  
`>false .xr`  
`0x0000000000000000`  

However any non-zero integer is treated as a true value.

These values are chosen so that binary operations and, or, xor are equivalently logical operations in boolean contexts.   
