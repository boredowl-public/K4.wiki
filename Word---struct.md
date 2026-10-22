# struct

Define a named packed binary type from a definition string.

### Stack notation

`( definition-string -- ) struct TypeName`

```forth
." sequence:u16,temp:i16,state:u8" struct Reading
Reading outgoing
42 outgoing.sequence!
```

Types and instances are created at interpreter level. Payload fields are packed
in declaration order without padding; multibyte values are little-endian. Instances
start with zeroed payloads. Supported types are `i8/u8`, `i16/u16`, `i24/u24`,
`i32/u32` and `f32`; `*count` declares an array.

Structs provide generated accessors, `.bytes`, `.size`, `.copy!`, `.meta`,
`.constructor` and `.receive`. K4 methods and non-payload class fields/parameters
can be added separately. Later state declarations affect only newly constructed
instances; later method definitions are shared by existing instances as well.

See [Structs in K4](K4-Structs) for complete examples and reception rules, and
[Packed Structures and K4–J4 Interoperability](Packed-Structures-and-K4–J4-Interoperability)
for the shared wire format.
