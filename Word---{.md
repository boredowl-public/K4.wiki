# {

`<args> <locals> {` - Creates a frame with <args> arguments and <locals> local variables. Args are on the stack before the frame is created. Locals are added to the stack when the frame is created.

This is done by placing the "frame-pointer" at a location on the stack after the argument values and the local values.

### Stack Notation

`<args> <locals> -> <new-stack-frame>`

_The new stack frame is empty (ie trying to pop anything from the new frame is a stack underflow). The local variables exist on the stack just before the new stack frame_

### Example:

`example`   


...

### See also: