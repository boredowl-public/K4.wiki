# addr

Push the dictionary-header address of the next named K4 word. `addr` reads the next token as a name; it does not take the name from the data stack.

### Stack Notation

`( -- word-address )`

The general form is:

```k4
addr word-name
```

### Example

```k4
: sample 123 ;
addr sample execute .
```

This prints `123`. `addr sample` supplies the word-header address required by `execute`.

Vocabulary qualification follows the normal K4 name-resolution rules. If the named word cannot be found, `addr` pushes zero.

The result is a word-header address, not the parameter-field address used by `fetch` and `store`. Use `'` to obtain the parameter address directly, or `''` to convert a word-header address already on the stack.

### See also

[`execute`](https://github.com/boredowl-public/K4/wiki/Word---execute), [`lookup`](https://github.com/boredowl-public/K4/wiki/Word---lookup), [`ident`](https://github.com/boredowl-public/K4/wiki/Word---ident), [`follow`](https://github.com/boredowl-public/K4/wiki/Word---follow), [`'`](https://github.com/boredowl-public/K4/wiki/Word---(tick)), [`''`](https://github.com/boredowl-public/K4/wiki/Word-'')
