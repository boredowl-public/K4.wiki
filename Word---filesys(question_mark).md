# filesys?

Report whether the current K4 platform provides filesystem operations.

### Stack Notation

`filesys? -> <available?>`

### Example

`filesys? .`

This prints a K4 boolean. A true result means that filesystem words such as `file?`, `openr`, and `openw` are available for use on the current platform.

### Notes

The meaning of availability is platform-defined. POSIX implementations report true. An embedded implementation may use the result to reflect whether suitable storage, such as an SD card or flash filesystem, is available. Consult the individual system documentation.

`filesys?` does not consume a filename and does not test whether a particular path exists; use [`file?`](https://github.com/boredowl-public/K4/wiki/Word---file(question_mark)) for that.

### See also

[`file?`](https://github.com/boredowl-public/K4/wiki/Word---file(question_mark)), [`openr`](https://github.com/boredowl-public/K4/wiki/Word---openr), [`openw`](https://github.com/boredowl-public/K4/wiki/Word---openw)