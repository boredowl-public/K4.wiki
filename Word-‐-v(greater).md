# v>

Push the current vocabulary object's address onto the data stack. It can be passed to `<v` later to restore that vocabulary.

### Stack Notation

`( -- vocabulary-address )`

### Example

```forth
vocab foo
vocab bar
setvocab foo
v>
setvocab bar
<v
```

After `<v`, `foo` is current again. Code between `v>` and `<v` must preserve the saved address's position on the data stack.

### See also

[`Vocabularies`](https://github.com/boredowl-public/K4/wiki/Vocabularies), [`<v`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-v(less)), [`setvocab`](https://github.com/boredowl-public/K4/wiki/Word---setvocab), [`?vocab`](https://github.com/boredowl-public/K4/wiki/Word---(question_mark)vocab)
