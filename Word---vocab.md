# vocab

Create a new vocabulary using the next token as its name. The new vocabulary is initially empty and is not selected automatically. Vocabulary names cannot be redefined.

### Stack Notation

`( -- )`

### Example

```forth
vocab settings
vocabs
```

Example output:

```text
             _::    194 words    (current)
      settings::      0 words
```

Use `setvocab settings` to make the new vocabulary current.

### See also

[`Vocabularies`](https://github.com/boredowl-public/K4/wiki/Vocabularies), [`$vocab`](https://github.com/boredowl-public/K4/wiki/Word---$vocab), [`setvocab`](https://github.com/boredowl-public/K4/wiki/Word---setvocab), [`vocabs`](https://github.com/boredowl-public/K4/wiki/Word---vocabs)
