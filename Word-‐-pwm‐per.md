# pwm-per

Return the current full-scale period count for an APQ232 PWM channel.

### Stack Notation

`<channel> pwm-per -> <period-count>`

### Description

Returns the selected channel's timer `PER` register. Use this value as the upper bound when selecting the raw duty count supplied to `pwm`.

Channel 0 uses TCC1. Channels 1 and 2 share TCC2 and therefore return the same period. Valid channels are 0 through 2; an invalid channel reports an execution error.

### Notes

The APQ232 timers are 16-bit, so the returned value is at most 65535. This word is installed only for the APQ232 frontend.

### See also

[`pwm`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwm), [`pwm-freq`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwm%E2%80%90freq), [`pwmset`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwmset)