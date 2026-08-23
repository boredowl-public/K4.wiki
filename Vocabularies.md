# Vocabularies

K4 vocabularies are named sections of the dictionary. They serve the same broad purpose as namespaces or modules in other languages: two vocabularies can contain words with the same name, and a program can say which version it wants.

This tutorial starts with the normal interactive workflow, then covers qualification, dynamic vocabulary names, temporary switching, and the lookup rules that matter when a program grows.

## 1. The system vocabulary and the current vocabulary

K4 starts with a system vocabulary named `_`. It contains the built-in words. At any moment, one vocabulary is **current**.

The current vocabulary has two jobs:

1. New definitions are added to it.
2. K4 begins unqualified name lookup there.

When an application vocabulary is current, K4 searches it first and the system vocabulary second. Consequently, application words can still use built-ins such as `dup`, `.`, and `+` without qualifying them.

You can see the available vocabularies with:

```forth
vocabs
```

A fresh system will show output similar to:

```text
             _::    194 words    (current)
```

The exact word count depends on the build.

## 2. Create and select a vocabulary

`vocab` creates a vocabulary using the next token as its name. Creation does **not** select it, so use `setvocab` when definitions should go into it.

```forth
vocab sensors
setvocab sensors

: temperature 25 ;
: pressure 1013 ;
```

Both definitions now belong to `sensors`.

Check the result:

```forth
vocabs
4 words
```

`vocabs` lists every vocabulary and marks the current one. `words` lists the words in the current vocabulary; the number before it is the number of display columns.

Example `vocabs` output:

```text
             _::    194 words
       sensors::      2 words    (current)
```

Vocabulary names are unique. Attempting to create `sensors` again produces:

```text
Vocabulary 'sensors' cannot be redefined
```

Likewise, selecting a name that has not been created produces an error:

```text
'unknown' is not a vocabulary
```

## 3. Understand lookup and shadowing

Suppose two application vocabularies define a word called `status`:

```forth
vocab sensors
setvocab sensors
: status 100 . ;

vocab network
setvocab network
: status 200 . ;
```

Because `network` is current, the unqualified name runs `network::status`:

```forth
status       (* prints 200 *)
```

Select `sensors` and the same source text resolves differently:

```forth
setvocab sensors
status       (* prints 100 *)
```

Within one vocabulary, lookup follows the normal K4 dictionary chain from newest definition to oldest. A newer definition therefore shadows an older word of the same name in that vocabulary.

An application word can also shadow a system word. That can be useful, but it can make code difficult to read. Prefer distinctive names unless overriding the system meaning is intentional.

## 4. Use qualified names

Qualification selects the vocabulary from which lookup starts, without changing the current vocabulary:

```forth
sensors::status
network::status
```

The general form is:

```text
vocabulary::word
```

This is useful at module boundaries because the dependency is visible in the source. It also resolves collisions without repeatedly changing the current vocabulary.

There is also a wildcard qualifier:

```forth
*::status
```

`*::word` searches all vocabularies in vocabulary creation order and uses the first match. Because adding or reordering vocabulary creation can change which match wins, use the wildcard mainly for discovery or when the first-match rule is deliberate. Use a named qualifier when correctness depends on a particular definition.

### A source-level lookup detail

K4's implementation treats the system vocabulary as a fallback when lookup starts in a specific application vocabulary. This applies to ordinary unqualified lookup and to a named qualifier. Thus a qualified expression whose word is absent from the named application vocabulary may still resolve to a system word of that name. Qualification is best understood as “start in this vocabulary,” not as an access-control boundary.

## 5. Build a small modular example

The following session separates sensor acquisition from display formatting:

```forth
vocab sensors
setvocab sensors
: temperature 25 ;
: pressure 1013 ;

vocab display
setvocab display
: reading
    sensors::temperature .
    sensors::pressure .
;

reading
```

The word `display::reading` is compiled into `display`, while its qualified references explicitly use definitions from `sensors`.

This pattern scales well:

- Create one vocabulary per coherent subsystem.
- Select that vocabulary while defining its implementation.
- Use qualified names when calling across subsystem boundaries.
- Keep generally useful primitives in the system vocabulary or a clearly named shared vocabulary.

## 6. Temporarily switch and restore

`v>` pushes the address of the current vocabulary. `<v` consumes a vocabulary address and selects it.

```forth
setvocab display
v>                  (* save display *)
setvocab sensors

temperature .

<v                  (* restore display *)
```

The stack effects are:

```forth
v>   ( -- vocabulary-address )
<v   ( vocabulary-address -- )
```

The saved address must still be on top of the data stack when `<v` runs. This example is unsafe:

```forth
v>
setvocab sensors
123
<v                  (* 123 is consumed, not the saved address *)
```

If code between the two operations uses the data stack, store the vocabulary address somewhere appropriate or arrange the stack explicitly. `<v` reports `stack value is not a vocabulary` when the value does not identify a vocabulary. Treat vocabulary addresses as opaque handles: obtain them from `v>` or `?vocab`, and do not perform arithmetic on them.

For a simple call to a known word, qualification is usually clearer and safer than a temporary switch:

```forth
sensors::temperature .
```

## 7. Work with vocabulary names held in strings

K4 provides string-driven counterparts for programs that do not know the vocabulary name until run time:

```forth
." archive" $vocab
." archive" !vocab
." archive" ?vocab
```

Their stack effects are:

| Word | Stack effect | Purpose |
| --- | --- | --- |
| `$vocab` | `( string-address -- )` | Create the named vocabulary. |
| `!vocab` | `( string-address -- )` | Make the named vocabulary current. |
| `?vocab` | `( string-address -- vocabulary-address \| 0 )` | Return its address, or zero if it does not exist. |

For example, a program can look up a vocabulary handle and later pass it to `<v`:

```forth
." sensors" ?vocab
```

The result is non-zero after `sensors` has been created. Check for zero before treating a dynamic lookup result as a vocabulary address.

Use token forms for fixed source-code names and string forms for run-time names:

| Fixed at authoring time | Determined at run time |
| --- | --- |
| `vocab sensors` | `." sensors" $vocab` |
| `setvocab sensors` | `." sensors" !vocab` |
| `sensors::temperature` | `." sensors" ?vocab` followed by address-based handling |

## 8. A practical development workflow

For each module, use this sequence:

```forth
vocab module-name
setvocab module-name

(* module definitions *)

vocabs
4 words
```

During testing:

```forth
module-name::public-word
```

This keeps definition placement intentional and tests independent of whichever vocabulary happens to be current.

When diagnosing a surprising result, ask these questions in order:

1. Which vocabulary is marked current by `vocabs`?
2. Was the word defined while that vocabulary was current?
3. Is a newer word with the same name shadowing it?
4. Would a qualified call select the intended definition?
5. Is `*::word` finding an earlier-created vocabulary than expected?
6. Did temporary-switching code leave the saved vocabulary address at the top of the stack?

## 9. How K4 represents vocabularies

The source code makes the user-visible behavior easier to remember:

- A vocabulary is a dictionary word marked with the `WT_VOCAB` flag.
- K4 keeps vocabulary headers in a linked list, in creation order.
- Each vocabulary header points to the newest word in that vocabulary's own dictionary chain.
- `Dict.dictionary` points to the current vocabulary.
- Registering a normal word links it at the head of the current vocabulary's chain.
- The initial `_` vocabulary points at the built-in flash dictionary.

This explains why vocabulary creation order controls wildcard lookup, why recent definitions shadow older definitions, and why selecting a vocabulary controls both definition placement and ordinary name resolution.

## 10. Vocabulary word reference

| Word | Stack effect | Meaning |
| --- | --- | --- |
| [`vocab`](https://github.com/boredowl-public/K4/wiki/Word---vocab) | `( -- )` | Create a vocabulary named by the next token. |
| [`$vocab`](https://github.com/boredowl-public/K4/wiki/Word---$vocab) | `( string-address -- )` | Create a vocabulary named by a string. |
| [`setvocab`](https://github.com/boredowl-public/K4/wiki/Word---setvocab) | `( -- )` | Select the vocabulary named by the next token. |
| [`!vocab`](https://github.com/boredowl-public/K4/wiki/Word---!vocab) | `( string-address -- )` | Select a vocabulary by string name. |
| [`?vocab`](https://github.com/boredowl-public/K4/wiki/Word---(question_mark)vocab) | `( string-address -- vocabulary-address \| 0 )` | Find a vocabulary by string name. |
| [`vocabs`](https://github.com/boredowl-public/K4/wiki/Word---vocabs) | `( -- )` | List all vocabularies and mark the current one. |
| [`words`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-words) | `( columns -- )` | List words in the current vocabulary. |
| [`v>`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-v(greater)) | `( -- vocabulary-address )` | Push the current vocabulary address. |
| [`<v`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-v(less)) | `( vocabulary-address -- )` | Select a vocabulary by address. |

## Further reading

- [Compilation](https://github.com/boredowl-public/K4/wiki/Compilation), for how dictionary words are compiled
- [Dictionaries and Words](https://github.com/boredowl-public/K4/wiki/Dictionaries-and-Words), for K4's underlying dictionary model
- [K4 index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words), for the complete word reference
