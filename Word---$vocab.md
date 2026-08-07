# $vocab

Create a vocabulary whose name is supplied as a string address. The new vocabulary is initially empty and is not selected automatically. Vocabulary names cannot be redefined.

### Stack Notation

`( string-address -- )`

### Example

```forth
." settings" $vocab
vocabs
```

Example output:

```text
             _::    194 words    (current)
      settings::      0 words
```

### See also

[`Vocabularies`](https://github.com/boredowl-public/K4/wiki/Vocabularies), [`vocab`](https://github.com/boredowl-public/K4/wiki/Word---vocab), [`!vocab`](https://github.com/boredowl-public/K4/wiki/Word---!vocab), [`?vocab`](https://github.com/boredowl-public/K4/wiki/Word---(question_mark)vocab)
