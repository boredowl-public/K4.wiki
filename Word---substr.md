# substr

Copy part of a string into K4's `StringBuffer`.

`start` and a positive `end` are one-based and inclusive. An `end` of zero, or one beyond the source length, copies through the end of the string. A negative `end` is calculated back from the source length.

The word does not push the `StringBuffer` address; use `$>` to retrieve it.

### Stack Notation

`( start end string-address -- )`

### Example

```k4
1 3 ." Kairos" substr
$> .s
```

This copies and prints `Kai`.

An invalid start reports `start is outside of string`. A negative end before the selected start reports `end is before start`.

### See also

[`String Handling`](https://github.com/boredowl-public/K4/wiki/String-Handling), [`$>`](https://github.com/boredowl-public/K4/wiki/Word---$(greater)), [`strloc`](https://github.com/boredowl-public/K4/wiki/Word---strloc)
