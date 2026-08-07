# Vocabularies

Vocabularies divide the K4 dictionary into named namespaces. Each vocabulary contains its own chain of word definitions, and one vocabulary is selected as the **current vocabulary**. New definitions are added to the current vocabulary.

An unqualified word is searched for in the current vocabulary first and then in the system vocabulary. This keeps application words separate without hiding the normal K4 system words.

## Creating and selecting a vocabulary

```forth
vocab sensors
setvocab sensors

: temperature 25 ;
: pressure 1013 ;
```

`vocab sensors` creates a vocabulary named `sensors`. Vocabulary names must be unique. `setvocab sensors` makes it current, so the two new definitions are added to `sensors`.

Trying to create the same vocabulary again reports:

```text
Vocabulary 'sensors' cannot be redefined
```

Trying to select an unknown vocabulary reports:

```text
'sensors' is not a vocabulary
```

## Qualified names

A word can be referenced without changing the current vocabulary by prefixing it with its vocabulary name and `::`:

```forth
sensors::temperature .
```

The general form is `vocabulary::word`. The wildcard form `*::word` searches all vocabularies. When several vocabularies contain the same name, the wildcard search follows vocabulary creation order.

## Listing vocabularies and words

`vocabs` lists every vocabulary, its number of words, and marks the current one:

```text
             _::    194 words
       sensors::      2 words    (current)
```

`4 words` lists words in the current vocabulary using four display columns.

## Temporarily changing vocabulary

`v>` saves the current vocabulary address on the data stack. `<v` consumes a vocabulary address and makes that vocabulary current:

```forth
v>
setvocab sensors

(* application code *)

<v
```

Code between `v>` and `<v` must preserve the saved value's position on the data stack. `<v` rejects an address that is not a vocabulary.

## Using names held in strings

The string forms are useful when a vocabulary name is determined at run time:

```forth
." sensors" $vocab
." sensors" !vocab
." sensors" ?vocab
```

`$vocab` creates the named vocabulary, `!vocab` selects it, and `?vocab` returns its vocabulary address or zero when it does not exist.

## Vocabulary words

| Word | Stack notation | Function |
| --- | --- | --- |
| [`vocab`](https://github.com/boredowl-public/K4/wiki/Word---vocab) | `( -- )` | Create a vocabulary named by the following token. |
| [`$vocab`](https://github.com/boredowl-public/K4/wiki/Word---$vocab) | `( string-address -- )` | Create a vocabulary named by a string. |
| [`setvocab`](https://github.com/boredowl-public/K4/wiki/Word---setvocab) | `( -- )` | Select the vocabulary named by the following token. |
| [`!vocab`](https://github.com/boredowl-public/K4/wiki/Word---!vocab) | `( string-address -- )` | Select the vocabulary named by a string. |
| [`?vocab`](https://github.com/boredowl-public/K4/wiki/Word---(question_mark)vocab) | `( string-address -- vocabulary-address\|0 )` | Find a vocabulary by name. |
| [`vocabs`](https://github.com/boredowl-public/K4/wiki/Word---vocabs) | `( -- )` | List all vocabularies. |
| [`v>`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-v(greater)) | `( -- vocabulary-address )` | Save the current vocabulary address. |
| [`<v`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-v(less)) | `( vocabulary-address -- )` | Select a vocabulary by address. |
