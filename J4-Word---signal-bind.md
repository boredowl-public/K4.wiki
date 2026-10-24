# signal-bind

`( signum receiver -- )`

Bind a live named struct instance to a signal number (0–65535). The instance needs allocated source/signum parameters and a colon-defined `.received` method. On delivery, validate exact size, copy payload, set source/signum and call `.received`. One binding per signal; later bindings replace earlier ones. Other attached handlers remain independent.

See [J4 structs](J4-Structs) for complete examples, restrictions and K4 interoperability.
