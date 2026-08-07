# strcmp

Compare two strings without regard to letter case. Characters are converted to uppercase for comparison.

The intended result is `-1` when `left` is less than `right`, zero when they are equal, and `1` when `left` is greater than `right`.

### Stack Notation

`( left right -- -1 | 0 | 1 )`

### Example

```k4
: compare-folded ." K4" ." k4" strcmp . ;
```

The example prints `0`.

Use compiled string literals, variables or separate buffers when supplying two operands. Entering two interactive `."` strings consecutively reuses `StringBuffer`, so both stack addresses would refer to the second string.

### Current-source note

The current comparison helper tests `left < right` twice and never tests `left > right`. Consequently, some greater-than comparisons of equal-length strings incorrectly return zero. The `1` result above is the contract stated by the source comments and requires that branch to be corrected.

### See also

[`String Handling`](https://github.com/boredowl-public/K4/wiki/String-Handling), [`strcmpx`](https://github.com/boredowl-public/K4/wiki/Word---strcmpx), [`strloc`](https://github.com/boredowl-public/K4/wiki/Word---strloc)
