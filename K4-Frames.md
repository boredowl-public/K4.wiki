# Frames

K4 offers a mechanism that allows a way to isolated a block of the stack. This mechanism allows for 'arguments' and 'locals'. Arguments are values fed into the code block, and locals are temporary variables that can be fetched and stored, but they exist on the stack only during the life of the frame. Any number of values remaining on the stack can be 'returned' from the frame - that is, they are saved back onto the top of the stack after the frame is destroyed.

The general form of a frame is:

`<arg-values> <n-args> <n-locals> { <words> }`    
`<arg-values> <n-args> <n-locals> { <words> <n-returns> ->}`    

The first form does not return values whearas the second returns n-returns values. 