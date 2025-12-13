### Welcome to the K4 wiki!

This wiki provides an on-line reference for the K4 language and operating system

## Language Topics

[Stacks and Stack Notation](https://github.com/boredowl-public/K4/wiki/The-Stack-and-Stack-Notation).  
[Tokens, Numbers and Strings](https://github.com/boredowl-public/K4/wiki/Tokens).  
[String Handling](https://github.com/boredowl-public/K4/wiki/String-Handling). 

## Index of words:

### Basic

| Word | Function |
| -------------- | ---------------------------------------------------------- |
[false](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-false) | push false to stack  
[true](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-true) | push true to stack  
[(\* , \*)](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-comment-blocks) |    Comment blocks    

### Execution and debug

| Word | Function |
| -------------- | ---------------------------------------------------------- |
| [words](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-words)        | list all the words in the current vocabulary  
             
### Console I/O

| Word | Function |
| -------------- | ---------------------------------------------------------- |
| [input](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-input) | Wait for a line of input from user  
| [spaces](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-spaces) | print n spaces on console   
| [space](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-space) | print one space on console   
| flush | flush output to console  
| [emit](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-emit) | emit a single character  

### Persistent Variables

| Word | Function |
| -------------- | ---------------------------------------------------------- |
++|[presume](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-presume) | Resume writing peristent values
     | Resumes writing of persistent values 
++|[ppause](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-ppause) | Pause writing persistent values, buffer writes only
      | Stops writiing persistent values to hardware
++|[pload](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pload) | Load all persistent variables for a vocabulary
       | Loads all persistent values for a given dictionary   
| [psave](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-psave)       | Save a variable to persistent storage

### Floating Point

| Word | Function |
| -------------- | ---------------------------------------------------------- |
++|[f>](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-f(greater)) | floating point greater-than
           | floating point greater than  
++|[f<](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-f(less)) | floating point less-than
           | floating point less than  
++|[feq](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-feq) | floating point equality
          | floating point equality  
+fe
++|[fln](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-fln) | Take the floating point natural logarithm
            
++|[fpow](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-fpow) | Floating point x^y

++|[ftan](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-ftan) | Floating point tangent function
           
++|[fcos](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-fcos) | Floating point cosine function

++|[fsin](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-fsin) | Floating point sine function
           
++|[fpi](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-fpi) | Load the floating point constant 'pi'

++|[f/](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-f(slash)) | Floating point division
             
++|[f*](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-f(star)) | Floating point multiplication
             
++|[f-](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-f-) | Floating point subtraction
             
++|[f+](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-f+) | Floating point addition

++|[ftoi](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-ftoi) | Convert a float to an integer on stack
           
++|[itof](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-itof) | Convert an integer to a float on stack

++|[stof](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-stof) | Parse a string to a float on the stack
           
++|[.f](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-(dot)f) | Print the tos as a float with given precision

++|[floats?](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-floats(question_mark)) | Push true/false if floating point is supported


### Strings

| Word | Function |
| -------------- | ---------------------------------------------------------- |
++|[&](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-&) | Special string operator. See Strings
              
++|[sreplace](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-sreplace) | Replace occurences of one string in another
       
++|[strip](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-strip) | Strip whitespace from a string

++|[stoi](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-stoi) | Parse a string to an integer
           
++|[substr](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-substr) | Slice a portion of a string

++|[strloc](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-strloc) | Find the first occurrence of one string in another
         
++|[strcpy](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-strcpy) | Copy a string into a new variable

++|[strapp](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-strapp) | Append on string onto another
         
++|[strcmpx](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-strcmpx) | Compare two strings exactly

+strcmp         
++|[strlen](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-strlen) | Push the length of the string. If not string, throw error


### Frames

| Word | Function |
| -------------- | ---------------------------------------------------------- |
++|[->}](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90--(greater)}) | Close a code frame, returning values
            
++|[{?](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-{(question_mark)) | like 'stack' but for current frame

++|[#st](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-#st) | Store the tos to a frame local variable
            
++|[#ld](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-#ld) | Load a frame local variable to the tos

++|[()](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-()) | Load a frame argument to the tos
             
+}
+{

### Blocks

| Word | Function |
| -------------- | ---------------------------------------------------------- |
++|[blkwr](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-blkwr) |           
++|[blkrd](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-blkrd) |           
++|[blk&](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-blk&) |            
++|[blkcl](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-blkcl) |           
++|[blkcr](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-blkcr) |           
++|[blkop](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-blkop) |   

### Interrupts
        
| Word | Function |
| -------------- | ---------------------------------------------------------- |
++|[interrupt](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-interrupt) | Fire an interrupt for given vector
      
++|[ienable](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-ienable) | Enable/Disable interrupts for a specific vector
        
+vector         
++|[nop](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-nop) | No-operation word


### Variables

| Word | Function |
| -------------- | ---------------------------------------------------------- |
++|[?flags](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-(question_mark)flags) | Given the address of a word, push the flags for that word
         
+flags          

### Files

| Word | Function |
| -------------- | ---------------------------------------------------------- |
++|[closew](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-closew) |          
++|[closer](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-closer) |          
+write          
++|[readn](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-readn) |           
++|[readd](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-readd) |           
++|[openw](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-openw) |           
++|[openr](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-openr) |           
++|[file?](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-file(question_mark)) | Push true if system supports file operations
          
++|[filesys?](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-filesys(question_mark)) | Push true if a file system is mounted (eg SD card)


### Utility

| Word | Function |
| -------------- | ---------------------------------------------------------- |
++|[random](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-random) | Generate a random number over the integer range available


### Time Keeping

| Word | Function |
| -------------- | ---------------------------------------------------------- |
++|[daysec](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-daysec) | Push a number between 0 and 86399 which is the second of the day
         
++|[epoch](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-epoch) | The Unix epoch time (seconds)


### Unclassified (Yet)

| Word | Function |
| -------------- | ---------------------------------------------------------- |
+red            |
++|[slen](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-slen) | Push length of given string. If not string push 0
           |
++|[#>](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-#(greater)) | Push the address of the OutputBuffer
             |
++|[$hist](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-$hist) |           |
++|[$cmd](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-$cmd) |            |
++|[$@](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-$@) |              |
++|[$!](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-$!) |              |
++|[$>](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-$(greater)) | Push the address of the StringBuffer
             |
++|[MAXSTR](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-MAXSTR) | Push the size of the largest string to be stored in either the StringBuffer or OutputBuffer
         | A constant that constrains the maximum system string size (StringBuffer, OutputBuffer) 
++|[!->](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-!-(greater)) |             |
+->             
++|[]c](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-]c) |              
+]              
+\<\<n            
+\>\>n            
+\<\<             
+\>\>             
++|[1-](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-1-) | Decrement tos
             
++|[1+](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-1+) | Increment tos
             
++|[forget](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-forget) | Forget a word in the dictionary
         
+'              
++|[longdump](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-longdump) | Display n numbers at an address
       | Displays memory area as longs integers in hexadecimal
++|[hexdump](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-hexdump) | Display n bytes in hexadecimal at an address
        | Displays memory are as bytes in hexadecimal
++|[type](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-type) |            
++|[allotable](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-allotable) | Push the available space in the dictionary (in bytes)
      | Displays the available space remaining in dictionary
+,              
++|[allotn](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-allotn) | Allocate n numbers after the most recently created word
         
++|[allotc](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-allotc) | Allocate c bytes after the most recently created word
         
+create         
++|[quit](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-quit) |            

### Control Structures
  
| Word | Function |
| -------------- | ---------------------------------------------------------- |
++|[leave](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-leave) | exits a loop
          
++|[repeat](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-repeat) |          
++|[while](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-while) | begins a loop and continues while a condition is true
          
++|[until](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-until) | match a 'begin' word. Loops until 'true' on tos
          
+begin          
++|[abort](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-abort) |           
++|[-J](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90--J) | Push the limit-index of outer loop
             
++|[-I](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90--I) | Push the limit-index of inner loop
             
+J              
+I              
++|[loop+](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-loop+) |           
+loop           
+do             
++|[else](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-else) | Breaks an if word block, code executes if if was false
           
++|[then](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-then) | Ends an if, ifnz, ifz word block
           
+ifnz           
+ifz            
+if             
++|[zero](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-zero) |            
++|[~](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-~) |               
+not            
++|[xor](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-xor) |             
+or             
+and            
+\=              
+\>              
+\<              
++|[!c](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-!c) | Store a byte at address
             
++|[@c](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-@c) | Fetch a byte from address
             
+!              
+store          
+@              
++|[fetch](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-fetch) | Fetch a number from address
          
++|[lookup](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-lookup) |          
++|[$variable](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-$variable) | Create a word to act as a variable. The name of the word comes from a string
      
+variable       
+constant       
++|[wordd](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-wordd) |           
++|[execd](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-execd) |           
+exit           
+execute        
++|[ident](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-ident) | Given and address, print the data at that address as a word identifier
          
++|[follow](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-follow) | Given the address of a word, push address of next word in dictionary
         
+addr           
+0-         | push the arithmetic negative of the tos    

### Stack manipulation

| Word | Function |
| -------------- | ---------------------------------------------------------- |
+stack         | Prints the stack 
++|[rstack](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-rstack) | Print the return stack
        | Prints the return stack 
++|[clear](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-clear) | Clear the stack
         | Clears the main stack 
++|[roll](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-roll) | Rotate the nth (from tos) element to tos (n>1)
           
++|[pick](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-pick) | Duplicate the nth item down the stack
           
+over           
++|[rot](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-rot) | Rotate the top 3 numbers on the stack bringing the third to the top
            
+over           
++|[drop](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-drop) | Pop tos and discard
           
++|[swap](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-swap) | Swap tos and tos-1
           
++|[dup](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-dup) | Duplicate tos
            
++|[r@](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-r@) |              
+r\<             
+\>r             
+\.?             
+\.\.d            
+\.\.x            
+\.\.             
+\.d      | Print top of stack as decimal number       
+\.x      | Print top of stack as hexadecimal number       
+\.       | Print top of stack       
++|[/%](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-(slash)%) | Quotient and remainder tos
       | Integer divide and remainder      
+%        | Integer modulus top of stack      
+/        | divides top of stack      
+\*       | multiplies top of stack       
+\-       | subtracts top of stack       
+\+       | adds top of stack       
++|["?](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-(double_quote)(question_mark)) | Push true if object addressed on tos is a string
       |      
++|[."](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-(dot)(double_quote)) | Start a string value
       | switch to string input tokenising      
+\;       | finish compiling a word       
++|[-:](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90--(colon)) | Decompile a word
       | decompile a word (beta)      
+:        | begin compiling a word      
++|[zz](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-zz) | Load integer 0 to tos
       | push 0 to stack      
++|[state](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-state) | Print the state of the interpreter
    | print system state (compiling/interpreting/deferred)      

### Vocabularies

| Word | Function |
| -------------- | ---------------------------------------------------------- |
++|[?vocab](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-(question_mark)vocab) | Push the root address of a named vocabulary
         |
++|[vocabs](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-vocabs) | Print a list of the vocabularies in the system
         | Displays all the vocabularies and the number of words in each
++|[!vocab](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-!vocab) | Given a string set the named vocabulary as default
         |
++|[setvocab](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-setvocab) | Given a token, set the vocabulary as default
       |
++|[$vocab](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-$vocab) | Create a vocabulary given a string for its name
         |
+vocab          |
++|[include](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-include) | Execute words from a file
        | Reads a file and executes it
++|[execbuffer](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-execbuffer) | Execute words from a string
     | Execute the string in the StringBuffer as a K4 statement

