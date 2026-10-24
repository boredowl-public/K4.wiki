# payload>struct

`( struct -- )`

The word is spelled `payload>struct`. Copy the current signal payload into an existing struct. Requires exactly the declared packed size; a mismatch raises an error before modifying the struct. Use in signal handling. This does not invoke `.received` or update source/signum parameters.

See [J4 structs](J4-Structs) for complete examples, restrictions and K4 interoperability.
