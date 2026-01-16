# Compilation

## The colon definition

### Recursion:

If an unidentified word is encountered during compilation, it is checked against the identity of the word being compiled. If they are the same, the word being compiled is used in the compilation. This feature allows recursive programming. For example:

`: fact dup 1 != if dup 1- fact * then ;`   

Defines a factorial function such that:

`1 fact . -> 1`   
`2 fact . -> 2`   
`3 fact . -> 6`   
`4 fact . -> 24 etc`   
