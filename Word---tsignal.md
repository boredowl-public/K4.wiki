# tsignal

Send an application signal to a logical K4net address.

### Stack Notation

`<destination> <signal-number> <length> <payload-address> ->`

The host logical address is `0xfffe`; `0xffff` is the broadcast logical address. Payload bytes are copied directly from memory.

### Example

```
variable rpm
100 rpm store
: sendrpm 0xfffe 0x0200 4 rpm tsignal ;
```

### See also

[`signal`](https://github.com/boredowl-public/K4/wiki/Word---signal), [Signals](https://github.com/boredowl-public/K4/wiki/Signals).
