# fln

<x> fln : push the natural log of x. If x is

### Stack Notation

`<float> -> <float>`

_If the argument is 0, the result be -inf_
_If the argument is <0, The result will be 'nan'

### Example:

`>0.0 fln fr`   
`-inf`   
`>0.00000001 fln fr`   
`-18.4`   
`>2.3 fln fr`   
`0.833`   
`>fe fln fr`   
`1`   
`>-1 fln fr`   
`nan`   
`>`   

### See also:

[`nan`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-nan)
