# :

"colon" is used to start the definition and compilation of new execution words. Immediately following the colon should be an identifier (which may or may not already exist in the dictionary), then a series of words that will be executed when the word is invoked. The series is ended by the `;` word.

If the identifier exists, a newer identifier is put into the dictionary and any use of that word will refer to the new definition given.

### Stack Notation

` -> `  

### Example:

`: pick random 100 % 1+ ;`     

The example defines a new word `pick`. The new word will generate a random number, calculate its remainder after division by 100 (`100 %`) and add one. Effectively using `pick` leaves a random number betwwn 1 and 100 on the stack.

### See also:

[Compilation]()   
[`;`](https://github.com/boredowl-public/K4/wiki/Word---;)  