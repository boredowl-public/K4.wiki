# !vocab

Select the vocabulary whose name is held in a string. New definitions are then added to that vocabulary, and unqualified lookup searches it before the system vocabulary.

### Stack Notation

`( string-address -- )`

### Example

```forth
vocab foo
." foo" !vocab
: answer 42 ;
```

Selecting a string that does not name a vocabulary produces an error.

### See also

[`Vocabularies`](https://github.com/boredowl-public/K4/wiki/Vocabularies), [`setvocab`](https://github.com/boredowl-public/K4/wiki/Word---setvocab), [`$vocab`](https://github.com/boredowl-public/K4/wiki/Word---$vocab), [`?vocab`](https://github.com/boredowl-public/K4/wiki/Word---(question_mark)vocab)
