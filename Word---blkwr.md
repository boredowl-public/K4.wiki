# blkwr

Given a block number, the currently open block file(*1) will store the block block buffer into that block int the file or storage.

### Stack Notation

`<n> blkwr ->`

### Example:

`blkwr` is typically used after editing or uploading the block buffer. Uploading the block buffer is done using signals (from the KAT application or equivalent software). As each block of a program is uploaded, KAT will issue a signal to execute `blkwr` to save the uploaded data.

### Notes:

1. Some systems do not have block files as such. The block storage in many systems is implemented as a single flat store (in a flash or eeprom storage area). In these systems, there is no need to use blkop/blkcl or blkcr. Those words will have no effect on the system and will not throw errors.


### See also:

Signals