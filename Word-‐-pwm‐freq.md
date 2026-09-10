# pwm-freq

Set the frequency associated with one APQ232 PWM channel.

### Stack Notation

`<channel> <hertz> pwm-freq -> <success?>`

### Description

Channel 0 is PA06 and uses TCC1. Channels 1 and 2 are PA00 and PA01 and share TCC2's period register, so setting the frequency for channel 1 or 2 necessarily changes both of those channels. The word returns true on success.

The channel must be 0 through 2 and the frequency must be positive and representable by the 16-bit timer using its 48 MHz divide-by-one clock. Invalid values report an execution error. Duty values greater than the new period are clamped.

### Notes

This word is installed only for the APQ232 frontend.

### See also

[`pwmset`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwmset), [`pwm-per`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwm%E2%80%90per), [`pwm`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pwm)