# append

[← Arrays](https://github.com/boredowl-public/K4/wiki/J4-KAT-Array-Words) | [J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words)

Append one complete slice to a dynamic array, increasing its highest dimension by one.

## Stack effect

~~~text
( value1 ... valuem array -- )
~~~

`m` is the product of the fixed dimensions. A one-dimensional dynamic array therefore takes one value per append; a dynamic array with four fixed columns takes four values.

## Example

~~~forth
1 dynarray log
1.0 log append
2.0 log append
~~~
