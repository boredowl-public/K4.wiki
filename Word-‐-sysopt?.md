# sysopt?

Display and validate the persistent Uniprobe system-options record.

### Stack Notation

`sysopt? -> <valid?>`

### Description

Reads the backend-resident system-options record and prints its frontend major override, frontend minor override, and logical-address override. It returns true when the record has valid magic and CRC values.

If the record is blank or invalid, the word prints that no valid record is present and returns false. A logical-address value of `0xff` is displayed as no override.

### Notes

An EEPROM transfer failure reports an execution error rather than returning false.

### See also

[`system-option`](https://github.com/boredowl-public/K4/wiki/Word---system-option), [`lu-address`](https://github.com/boredowl-public/K4/wiki/Word---lu-address), [Uniprobe System Words](https://github.com/boredowl-public/K4/wiki/Uniprobe-System-Words)