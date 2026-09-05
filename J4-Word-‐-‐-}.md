# `->}`

Return values and close the current frame.

```text
<values> <count> ->} -- <values>
```

The non-negative integer `count` specifies how many values to preserve. Those values are removed temporarily, the frame is closed, and the values are pushed back in their original order.

See [J4 Frames](https://github.com/boredowl-public/K4/wiki/J4-Frames).
