# strloc

Find `needle` within `haystack`. The documented result is the one-based position of the first match, or zero when no match is found.

### Stack Notation

`( needle haystack -- position | 0 )`

### Example

```k4
: locate-demo ." cat" ." the cat sat" strloc . ;
```

The intended result is `5`.

### Current-source note

The present implementation initialises its match pointer to the needle rather than the haystack and subtracts one from the final offset. Matches at the beginning, and some matches following partial comparisons, can therefore return an invalid position. This page states the contract recorded in the source comment; the implementation requires correction before that contract is reliable.

### See also

[`String Handling`](https://github.com/boredowl-public/K4/wiki/String-Handling), [`substr`](https://github.com/boredowl-public/K4/wiki/Word---substr), [`sreplace`](https://github.com/boredowl-public/K4/wiki/Word---sreplace), [`strcmp`](https://github.com/boredowl-public/K4/wiki/Word---strcmp)
