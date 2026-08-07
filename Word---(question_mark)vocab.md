# ?vocab

Find a vocabulary by a name held in a string. Push the address of the vocabulary object when it exists, or zero when it does not.

### Stack Notation

`( string-address -- vocabulary-address | 0 )`

### Example

```forth
vocab settings
." settings" ?vocab .x
." missing" ?vocab .
```

The first lookup prints a non-zero vocabulary address. The second prints zero. The returned address can be saved and later passed to `<v`.

### See also

[`Vocabularies`](https://github.com/boredowl-public/K4/wiki/Vocabularies), [`$vocab`](https://github.com/boredowl-public/K4/wiki/Word---$vocab), [`!vocab`](https://github.com/boredowl-public/K4/wiki/Word---!vocab), [`<v`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-v(less))
