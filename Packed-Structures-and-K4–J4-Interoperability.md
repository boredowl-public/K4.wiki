# Packed Structures and K4–J4 Interoperability

K4 and J4 use the same packed-structure definition language and binary wire format. A structure created in either language can therefore be transmitted as a signal payload and decoded by the other without field-by-field conversion.

Both implementations support custom struct methods, local fields/parameters and automatic static-schema reception. See [K4 structs](K4-Structs) and [J4 structs](J4-Structs) for the language-specific APIs. Local state and methods are not included in the packed payload.

For a worked example of a 16-bit field at an odd offset, see [Compact K4 and packed memory](Compact-K4-and-packed-memory). The core K4 words [`@16`](Word---@16) and [`!16`](Word---!16) use the same little-endian byte order as packed fields.

## Defining a structure

The declaration syntax is identical in K4 and J4:

```forth
." slope:f32,intercept:f32" struct HyperFit
HyperFit fit
```

The first line defines the structure class. The second creates a zero-initialised instance named `fit`.

Definitions contain comma-separated `field:type` or `field:type*n` entries. `*n` declares a fixed-size array.

Supported field types are:

| Type | Size | Meaning |
| --- | ---: | --- |
| `i8` | 1 byte | Signed integer |
| `u8` | 1 byte | Unsigned integer |
| `i16` | 2 bytes | Signed integer |
| `u16` | 2 bytes | Unsigned integer |
| `i24` | 3 bytes | Signed integer |
| `u24` | 3 bytes | Unsigned integer |
| `i32` | 4 bytes | Signed integer |
| `u32` | 4 bytes | Unsigned integer |
| `f32` | 4 bytes | IEEE-754 binary32 floating-point |

K4 must be built with floating-point support to read or write an `f32` field.

## Wire layout

Fields are packed in definition order with no padding. Multibyte integers and `f32` values are little-endian. Array elements are consecutive values of the declared element type.

For:

```forth
." slope:f32,intercept:f32" struct HyperFit
```

the eight-byte payload is:

| Offset | Length | Value |
| ---: | ---: | --- |
| 0 | 4 | `slope`, IEEE-754 binary32 little-endian |
| 4 | 4 | `intercept`, IEEE-754 binary32 little-endian |

There is no native-cell padding, so the representation is independent of the host implementation's cell size.

## Field access

Scalar fields use a getter and setter:

```forth
1.25 fit.slope!
fit.slope
```

Array fields use zero-based indexed access:

```forth
." samples:f32*4" struct Samples
Samples sample-set

2.5 2 sample-set.samples[!]
2 sample-set.samples[]
```

The common instance methods are:

| Method | Purpose |
| --- | --- |
| `object.field` | Fetch a scalar field |
| `object.field!` | Store a scalar field |
| `object.field[]` | Fetch an array element |
| `object.field[!]` | Store an array element |
| `object.size` | Return the exact packed size in bytes |
| `object.bytes` | Return the packed data representation |
| `object.copy!` | Replace the instance data from another packed payload |
| `object.meta` | Return the original field-definition string |
| `object.constructor` | Return interoperable constructor metadata |

## Constructor metadata

A field definition alone is insufficient to create a complete receiver because it does not carry the class and instance names. `object.constructor` produces a constructor string containing all three:

```forth
." slope:f32,intercept:f32" struct HyperFit HyperFit fit
```

This is valid constructor metadata in both K4 and J4. The receiver passes it to `struct-from`, which validates that it is strictly a structure declaration before creating anything. It does not accept arbitrary executable source.

The resulting instance has a zero-initialised payload. Constructor metadata does
not carry added local members, method definitions or receiver registrations.
Recreate those separately before constructing instances that require their state.
Metadata exchange here is explicit; automatic requests to discover an unknown
schema are not implemented by the K4 receiver dispatcher.

## J4 to K4

Define and populate the J4 structure:

```forth
." slope:f32,intercept:f32" struct HyperFit
HyperFit fit

Slope @ fit.slope!
Intercept @ fit.intercept!
```

Send constructor metadata first, followed by the packed data:

```forth
0x20f fit.constructor signal
0x210 fit signal
```

J4's existing `signal` word is unchanged. A J4 struct object supplies its packed bytes through the normal signal-payload interface, and a J4 string supplies its UTF-8 bytes.

On K4, the metadata handler receives an address and explicit payload length:

```forth
<metadata-address> <metadata-length> struct-from
```

This creates `HyperFit fit`. When signal `0x210` arrives, copy its payload into the instance:

```forth
<data-address> fit.copy!
```

The K4 `copy!` method copies exactly `fit.size` bytes. The signal handler must ensure the received payload is at least that long.

## K4 to J4

K4 sends the constructor string with its explicit length:

```forth
0x20f fit.constructor dup strlen swap signal
```

The stack presented to K4 `signal` is:

```text
<signal-number> <payload-length> <payload-address>
```

Send the packed data afterwards:

```forth
0x210 fit.size fit.bytes signal
```

At the J4 top level, a current metadata payload can be converted to a UTF-8 string and used to construct the class and instance. Do not put `struct-from` inside a compiled handler; it is a top-level defining word:

```forth
payload>string struct-from
```

The J4 data handler then copies the exactly sized current payload:

```forth
fit payload>struct
```

`payload>struct` rejects a payload whose length does not equal the declared structure size.

## Signal ordering

Use separate signal numbers for metadata and data. Send metadata before the first data payload and whenever the sender changes the definition, class name, or instance name.

A typical allocation is:

| Signal | Payload |
| --- | --- |
| `0x20f` | Constructor metadata |
| `0x210` | Packed structure data |

The actual signal numbers are application-defined; both endpoints must agree on them.

## Compatibility rules

For an interoperable definition:

- Use exactly the same constructor metadata on both sides.
- Do not depend on native C/C++ structure alignment.
- Treat `f32` as four-byte IEEE-754 binary32, even when J4 or host K4 calculations use a wider floating-point type.
- Preserve little-endian byte order.
- Check payload length before K4 `copy!`.
- Send constructor metadata before data when the receiving class or instance may not yet exist.
- Do not modify the retained string returned by K4 `.meta`.
- Constructor, class, instance, and field names must satisfy K4 identifier-length restrictions.

## Complete example

Sender in J4:

```forth
." slope:f32,intercept:f32" struct HyperFit
HyperFit fit

Slope @ fit.slope!
Intercept @ fit.intercept!

0x20f fit.constructor signal
0x210 fit signal
```

For a static-schema receiver in J4, use the complete [automatic reception example](J4-Structs#worked-example-automatic-reception-of-a-k4-payload).

For explicit metadata exchange, a compiled handler may save the metadata string in a parameter declared beforehand:

```forth
." " parameter pending-meta
: receive-meta payload>string pending-meta.set ;
```

After that handler has received metadata, process it at the **top level**, before accepting data:

```forth
pending-meta struct-from
```

This constructs only the layout and empty instance. It does not add local members, methods or a binding. With `fit` now defined, a manual data handler can use:

```forth
: receive-data fit payload>struct ;
```

Attach these handlers through the application's normal signal setup. Metadata and data require coordination: merely transmitting metadata first does not ensure the top-level construction has completed before data arrives. Existing class/instance names must not collide.

After receiving the data:

```forth
fit.slope
fit.intercept
```

return ordinary native floating-point values while the stored and transmitted representation remains binary32.
