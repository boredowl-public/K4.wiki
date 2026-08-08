# blk&

Push the address of the system-owned BlockBuffer.

### Stack Notation

`( -- block-buffer-address )`

### Example

```k4
." 1 2 + ." blk& strcpy
blkx
```

This copies the K4 text `1 2 + .` into BlockBuffer and then executes it, printing `3`.

BlockBuffer is shared working storage for K4 block operations. `blkrd` replaces its contents from block storage, `blkwr` writes its current contents to a block, and `blkx` executes its contents as K4 text. `blksz` reports the block-buffer size and block line length.

The address returned by `blk&` belongs to the platform's system interface; it is not dictionary storage and must not be freed or reallocated. Code writing through this address must stay within the size reported by `blksz`. Text placed in the buffer must be null-terminated before string or execution operations are used.

See [System Buffers](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words#system-buffers) for its relationship to StringBuffer, InputBuffer, and OutputBuffer.

### See also

[`Blocks`](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words#blocks), [`blkrd`](https://github.com/boredowl-public/K4/wiki/Word---blkrd), [`blkwr`](https://github.com/boredowl-public/K4/wiki/Word---blkwr), [`blkx`](https://github.com/boredowl-public/K4/wiki/Word---blkx), [`blksz`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-blksz), [`strcpy`](https://github.com/boredowl-public/K4/wiki/Word---strcpy)
