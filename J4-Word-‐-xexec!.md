# xexec!

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Run a command on a K4 logical unit through the active K4 connection without waiting for acknowledgement.

Logical address 1 identifies the directly connected hub. Commands for other logical addresses are routed through that hub. The logical address must be an integer from 0 through 65535.

## Stack effect

~~~text
( lu-address string -- )
~~~

## Example

~~~forth
2 ." reboot" xexec!
~~~

Use `xexec!` when the caller does not need confirmation that the command was received. An invalid logical address or the absence of an active K4 connection raises an exception.
