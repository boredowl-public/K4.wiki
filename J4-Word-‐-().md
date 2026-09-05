# `()`

Fetch an argument from the current frame.

```text
<index> () -- <argument>
```

Indexes are one-based. Argument 1 is the argument that was nearest TOS when the frame opened. An invalid index or the absence of an open frame reports an error.

See [J4 Frames](https://github.com/boredowl-public/K4/wiki/J4-Frames).
