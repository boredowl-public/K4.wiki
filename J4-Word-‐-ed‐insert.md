# ed-insert

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Insert a J4 Record into ExperimentalData using the system ID and run selected by ed-settings. The source is stored with the row. Record fields are serialized as JSON, preserving field names, numbers, Booleans, Strings, declaration order, and unassigned fields as null.

If the Record timestamp is null, ed-insert stamps it with the current epoch milliseconds immediately before insertion. An existing timestamp is preserved. The Record and database row use the same timestamp. The xfer column is initially SQL NULL.

## Stack effect
( source record -- )

## Example
    ." system-a" 1 ed-settings
    ." temperature,value" createRecord
    ." temperature" 21.5 over record
    ." value" 42 over record
    ." sensor-a" swap ed-insert

The data column stores JSON such as:

    {"temperature":21.5,"value":42.0}

On failure, databaseexception contains the error message.

[< Go to word index](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)