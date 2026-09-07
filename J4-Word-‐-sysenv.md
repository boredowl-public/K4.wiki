# sysenv

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Look up an operating-system environment variable available to the KAT process.

The environment-variable name is case-sensitive where required by the operating system. If the variable is not set, `sysenv` returns an empty String.

## Stack effect

~~~text
( name -- value )
~~~

## Example

~~~forth
." PATH" sysenv .
~~~
