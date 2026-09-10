# rdio

Read APQ232 backend-monitored digital inputs as a bit field.

### Stack Notation

`rdio -> <input-bits>`

### Description

Bit 0 reports the APQ232 `ADCINT` input on pin PA09. It is set when an ADC interrupt is pending. The physical signal is active-low, but `rdio` returns the logical asserted state.

All currently unused bits are zero.

### Notes

This word is installed only when the Uniprobe resolves an APQ232 frontend.

### See also

[`wrio`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-wrio), [Uniprobe System Words](https://github.com/boredowl-public/K4/wiki/Uniprobe-System-Words)