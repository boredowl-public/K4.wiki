# setvocab

Select the vocabulary named by the next token. New definitions are added to the selected vocabulary, and unqualified lookup searches it before the system vocabulary.

### Stack Notation

`( -- )`

### Example

```forth
vocab foo
setvocab foo
: answer 42 ;
vocabs
```

Example output includes:

```text
           foo::      1 words    (current)
```

Selecting a name that is not a vocabulary produces an error. On interactive systems the prompt may change to show the selected vocabulary.

### See also

[`Vocabularies`](https://github.com/boredowl-public/K4/wiki/Vocabularies), [`vocab`](https://github.com/boredowl-public/K4/wiki/Word---vocab), [`!vocab`](https://github.com/boredowl-public/K4/wiki/Word---!vocab), [`v>`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-v(greater)), [`<v`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-v(less))
