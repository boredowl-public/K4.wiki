# system-option

Store a persistent fallback frontend identity for a Uniprobe backend.

### Stack Notation

`<major> <minor> system-option -> <success?>`

### Description

`major` and `minor` must each be in the range 0 through 255. The word writes them to the backend-resident system-options record and returns true when the write succeeds. The override takes effect after reboot.

The stored frontend identity is only used when the live frontend identity EEPROM cannot be read or does not contain a valid signed identity. A valid live frontend identity always takes priority.

### Notes

The record is stored in the final 1024-byte block of the Uniprobe backend's 64 KB EEPROM at I²C address `0x57`. Updating the frontend override preserves any logical-address override already stored in the same record.

An invalid argument or EEPROM transfer failure reports an execution error.

### See also

[`sysopt?`](https://github.com/boredowl-public/K4/wiki/Word---sysopt(question_mark)), [`fe-sign`](https://github.com/boredowl-public/K4/wiki/Word---fe-sign), [`fe-confirm`](https://github.com/boredowl-public/K4/wiki/Word---fe-confirm), [Uniprobe System Words](https://github.com/boredowl-public/K4/wiki/Uniprobe-System-Words)