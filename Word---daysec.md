# daysec

Convert a time string to the number of elapsed seconds since midnight. The result is in the range 0 through 86399.

### Stack Notation

`<time-string> daysec -> <seconds>`

### Accepted formats

- `HH:MM`
- `HH:MM:SS`
- `YYYY/MM/DD`
- `YYYY/MM/DDTHH:MM` or `YYYY/MM/DDTHH:MM:SS`
- `YYYY/MM/DD HH:MM` or `YYYY/MM/DD HH:MM:SS`

Leading and trailing whitespace is permitted. When a date is supplied, it is validated but does not change the second-of-day result. A date without a time therefore produces zero.

Hours must be 0 through 23, and minutes and seconds must be 0 through 59. Years must be 1970 or later. Month lengths and leap years are validated.

### Example

`." 01:02:03" daysec .`  
`3723>`

`." 2024/02/29T23:59:59" daysec .`  
`86399>`

Malformed input, invalid field values, impossible dates, missing delimiters, and unexpected trailing characters produce a K4 execution error.

### Notes

`daysec` is present only when timekeeping support is included in the particular K4 implementation. Use [`time?`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-time%3F) when writing portable K4 code.

### See also

[Timekeeping in K4](https://github.com/boredowl-public/K4/wiki/Timekeeping-in-K4), [`time?`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-time%3F), [`now`](https://github.com/boredowl-public/K4/wiki/Word---now), [`epoch`](https://github.com/boredowl-public/K4/wiki/Word---epoch)