## Stack Notation

Throughout this wiki, words are accompanied by a section called "Stack Notation". Most words manipulate the [stack]() and even if they don't we need to know what they do to this data structure.

## The STACK

The main stack in K4 is the key data structure that you must understand. A stack is a last-in, first-out object which you can push data into and pop data out of.

## More Stacks

There are two other stacks that are used when operating K4. These are the “return stack” and the “if -stack”. The return stack is used by the loop control structures to hold the loop variables. This way, loops can be “nested”. The If stack is used by the if-then-else control structures to calculate how to “jump” between elements of your compiled words.
