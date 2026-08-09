# file?

Test whether a filesystem path exists.

### Stack Notation

`<path-string> file? -> <exists?>`

### Example

`." README.md" file? .`

This prints true when `README.md` exists relative to the platform's current working location, and false when it does not.

### Notes

The path must be supplied as a valid K4 string. Passing a value which is not a K4 string produces an execution error.

`file?` follows the path semantics of the target platform. On POSIX systems it uses `stat()`, so it returns true for any existing filesystem object, including a regular file, directory, device, or symbolic-link target. Relative paths are resolved from the process working directory.

Use [`filesys?`](https://github.com/boredowl-public/K4/wiki/Word---filesys(question_mark)) first when code may run on a platform without filesystem support.

### See also

[`filesys?`](https://github.com/boredowl-public/K4/wiki/Word---filesys(question_mark)), [`openr`](https://github.com/boredowl-public/K4/wiki/Word---openr), [`openw`](https://github.com/boredowl-public/K4/wiki/Word---openw)