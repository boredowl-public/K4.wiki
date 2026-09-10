# pwm

Set the duty count for an APQ232 PWM output.

### Stack Notation

`<channel> <counts> pwm -> <success?>`

### Description

Writes the selected PWM channel's compare register and returns true on success. Channel 0 drives PA06, channel 1 drives PA00, and channel 2 drives PA01.

`counts` must be between zero and the current value returned by `pwm-per`, inclusive. Zero selects zero duty. An invalid channel or count reports an execution error.

### Notes

Channels 1 and 2 have independent duty registers but share their frequency. This word is installed only for the APQ232 frontend.

### See also

[`pwm-per`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwm%E2%80%90per), [`pwm-freq`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwm%E2%80%90freq), [`pwmset`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwmset)