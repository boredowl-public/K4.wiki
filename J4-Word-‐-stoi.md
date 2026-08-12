# stoi

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Parse a decimal or 0x-prefixed integer String and report success.

## Stack effect

~~~text
( string -- number true | false )
~~~

## Example

~~~forth
." 0x20" stoi if . then
~~~
