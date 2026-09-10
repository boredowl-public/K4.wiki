# pwmset

Set every APQ232 PWM output to a common frequency.

### Stack Notation

`<hertz> pwmset -> <success?>`

### Description

Sets the TCC1 and TCC2 PWM timers to the requested positive frequency, thereby changing all three PWM channels, and returns true on success.

The timers use a 48 MHz clock with a fixed divide-by-one prescaler and 16-bit period registers. A frequency that cannot be represented reports an execution error. If the new period is smaller than an existing duty value, that duty value is clamped to the new period.

### Notes

This word is installed only for the APQ232 frontend. The PWM channels start at 1 kHz with zero duty.

### See also

[`pwm-freq`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwm%E2%80%90freq), [`pwm-per`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwm%E2%80%90per), [`pwm`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwm)