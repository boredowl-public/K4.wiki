# forget

Remove a word and all dictionary allocations made after it. `forget` reads the next token as its target, unlinks that target from the current vocabulary, and rewinds volatile dictionary storage to the target's address.

### Stack Notation

`( -- )`

The target name is parsed from the input stream rather than taken from the data stack:

```k4
forget target-name
```

### Example

```k4
: retained 7 ;
: target 8 ;
: newer 9 ;

forget target
```

After this operation, `retained` still exists, while both `target` and the more recently allocated `newer` have been removed.

`forget` is destructive. It invalidates addresses into the reclaimed region and can also remove later variables, strings, compiled definitions, and other dictionary objects. The implementation does not guard against targeting built-in or flash-resident words, so use it only with a suitable word in the volatile dictionary and take particular care when multiple vocabularies are in use.

### See also

[`words`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-words), [`vocab`](https://github.com/boredowl-public/K4/wiki/Word---vocab), [`Creating New Words`](https://github.com/boredowl-public/K4/wiki/Creating-New-Words)
