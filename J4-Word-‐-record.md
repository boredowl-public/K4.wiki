# record

[← J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | [K4 Index of words](https://github.com/boredowl-public/K4/wiki/K4-Index-of-words)

Store a number, Boolean, or String under an existing Record key.

## Stack effect

~~~text
( key data record -- )
~~~

## Example

~~~forth
." rpm,running" createRecord constant sample ." rpm" 125 sample record
~~~
