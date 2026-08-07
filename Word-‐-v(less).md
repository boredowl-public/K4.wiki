# <v

Consume a vocabulary object address from the data stack and make that vocabulary current. The address can come from `v>` or `?vocab`.

### Stack Notation

`( vocabulary-address -- )`

### Example

```forth
vocab foo
vocab bar
setvocab foo
v>
setvocab bar
<v
```

After `<v`, `foo` is current again. If the stack value does not identify a vocabulary, K4 reports `stack value is not a vocabulary`.

### See also

[`Vocabularies`](https://github.com/boredowl-public/K4/wiki/Vocabularies), [`v>`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-v(greater)), [`setvocab`](https://github.com/boredowl-public/K4/wiki/Word---setvocab), [`?vocab`](https://github.com/boredowl-public/K4/wiki/Word---(question_mark)vocab)
