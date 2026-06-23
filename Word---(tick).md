# ' (tick)

`' <word>` - Load the address of the parameter field of the referred word. Words all contain a single number known as the parameter. This word allows addressing that field. Knowing that address allows loading and saving values to that location.

* The parameter address is the last value in a word. Using the 'allotn' and 'allotc' extends the free memory above that address for use as storage (in arrays etc). The `]` and `]c` words facilitate indexing that space.

* Note that built-in words (words declared before loading definitions from a block file or the console) may be in flash or read only memory. While you can still index the address of these words, writing to the location will (in the least) fail and at worst cause a processor bus fault. 

### Stack Notation

`%stack%`

### Example:

`example`   


...

### See also: