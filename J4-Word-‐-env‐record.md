# env-record

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Insert a J4 Record into Environment using the system ID selected by env-settings. Record fields are serialized as JSON, preserving field names, numbers, Booleans, Strings, declaration order, and unassigned fields as null.

If the Record timestamp is null, env-record stamps it with the current epoch milliseconds immediately before insertion. An existing timestamp is preserved. The Record and database row use the same timestamp. The xfer column is initially SQL NULL.

## Stack effect
( record -- )

## Example
    ." system-a" env-settings
    ." temperature,humidity" createRecord
    ." temperature" 21.5 over record
    ." humidity" 45 over record
    env-record

The data column stores JSON such as:

    {"temperature":21.5,"humidity":45.0}

On failure, databaseexception contains the error message.

[< Go to word index](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)