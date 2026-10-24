# struct

`( definition-string -- ) struct ClassName`

Define a packed little-endian struct class. Run at the top level; then use `ClassName instanceName` to create zero-filled instances. Supports scalar and fixed-array i8/u8/i16/u16/i24/u24/i32/u32/f32 fields. Generated accessors, local fields/parameters and user methods are described in the guide.

See [J4 structs](J4-Structs) for complete examples, restrictions and K4 interoperability.
