# struct-from

`( constructor-string -- )`

Validate a restricted constructor string and create its class and zero-filled instance. Top-level only: using this inside a compiled word raises an error. Existing names are rejected. Metadata contains the layout and names, not custom methods, local members, bindings or values.

See [J4 structs](J4-Structs) for complete examples, restrictions and K4 interoperability.
