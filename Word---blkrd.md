# blkrd

Read a block from the current block store into the platform-owned BlockBuffer.

The value on top of the stack selects whether the loaded text is also executed:

- If false, `blkrd` reads the requested block into BlockBuffer and returns.
- If true, `blkrd` executes the block. It then continues reading and executing consecutive blocks while the final byte of each block indicates that the sequence continues.

The first argument is treated as an unsigned 16-bit block number.

### Stack Notation

`<block-number> <execute?> blkrd ->`

### Examples

Read block 7 into BlockBuffer without executing it:

`7 false blkrd`

Load and execute the block program beginning at block 0:

`0 true blkrd`

In the second form, execution may continue into blocks 1, 2, and so on, according to the continuation marker stored at the end of each block.

### Notes

A block store must have been made available by the target implementation. File-based systems normally require a block file to be opened with `blkop`; embedded systems may instead provide a fixed flash or EEPROM block store.

Each read replaces the contents of BlockBuffer. If a block cannot be read, `blkrd` stops and reports an execution error.

### See also

[`Blocks`](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words#blocks), [`System Buffers`](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words#system-buffers), [`blk&`](https://github.com/boredowl-public/K4/wiki/Word---blk&), [`blkop`](https://github.com/boredowl-public/K4/wiki/Word---blkop), [`blkx`](https://github.com/boredowl-public/K4/wiki/Word---blkx), [`blkwr`](https://github.com/boredowl-public/K4/wiki/Word---blkwr)
