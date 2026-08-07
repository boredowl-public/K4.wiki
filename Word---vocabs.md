# vocabs

Print all vocabularies in creation order. Each line contains the vocabulary name, its number of words, and an indicator when it is current.

### Stack Notation

`( -- )`

### Example

```forth
vocab settings
setvocab settings
vocabs
```

Example output:

```text
             _::    194 words
      settings::      0 words    (current)
```

### See also

[`Vocabularies`](https://github.com/boredowl-public/K4/wiki/Vocabularies), [`vocab`](https://github.com/boredowl-public/K4/wiki/Word---vocab), [`setvocab`](https://github.com/boredowl-public/K4/wiki/Word---setvocab), [`words`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-words)
