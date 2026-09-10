# wrio

Set an APQ232 backend-controlled digital output.

### Stack Notation

`<state> <index> wrio ->`

### Description

The current APQ232 implementation supports output index 0, `ADCRESET` on pin PA08. A non-zero state asserts reset; zero releases reset. The signal is active-low electrically, but `wrio` accepts the logical asserted state and performs the inversion internally.

### Example

`1 0 wrio` asserts ADC reset.  
`0 0 wrio` releases ADC reset.

### Notes

An unsupported index reports an execution error. This word is installed only when the Uniprobe resolves an APQ232 frontend.

### See also

[`rdio`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-rdio), [Uniprobe System Words](https://github.com/boredowl-public/K4/wiki/Uniprobe-System-Words)