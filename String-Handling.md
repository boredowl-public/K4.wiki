# What are Strings?

## What constitutes a string

The interpreter has a number of special cases that it uses to determine if an address points to a string:

* The address points to a word and the word has the WT_STRING flag set.   
* When a string constant is created it is automatically flagged as a string.  
* The `StringBuffer` is treated as a string by default.  
* The `InputBuffer` is treated as a string by default.
* The `OutputBuffer` is treated as a string by default.
* The `BlockBuffer` is treated as a string by default.

[See System Buffers](https://github.com/boredowl-public/K4/wiki/System-Buffers).  

## The StringBuffer

## String Literals

## String Variables

## But I don't want my reference to be printed/treated as a string!

`.d`
`.x`

## Language Extensions for Strings