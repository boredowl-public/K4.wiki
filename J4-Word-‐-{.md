# `{`

Open a frame containing arguments and local variables.

```text
<arguments> <nargs> <nlocals> { --
```

Both counts must be non-negative integers. The specified arguments are removed from the data stack and stored in the frame. Argument 1 is the argument that was nearest TOS. Locals are initially empty and use one-based indexes.

See [J4 Frames](https://github.com/boredowl-public/K4/wiki/J4-Frames).
