# follow

Follow one link in the K4 dictionary and replace a word-header address with the linked word-header address.

### Stack Notation

`( word-address -- linked-word-address )`

### Example

```k4
: first 1 ;
: second 2 ;
addr second follow ident
```

This prints `first`, because the dictionary link in `second` refers to the preceding word in that vocabulary.

For an ordinary word, `follow` returns its `prev` dictionary link. For a vocabulary header, it returns that vocabulary's root word. A zero input produces zero, which allows traversal to stop naturally at the end of a chain.

Except for the special zero case, `follow` assumes that its input is a valid word-header address and does not validate an arbitrary address before dereferencing it.

### See also

[`addr`](https://github.com/boredowl-public/K4/wiki/Word---addr), [`lookup`](https://github.com/boredowl-public/K4/wiki/Word---lookup), [`ident`](https://github.com/boredowl-public/K4/wiki/Word---ident), [`execute`](https://github.com/boredowl-public/K4/wiki/Word---execute)
