### Welcome to the K4 wiki!

This wiki provides an on-line reference for the K4 language and operating system

## Language Topics

[Stacks and Stack Notation](https://github.com/boredowl-public/K4/wiki/The-Stack-and-Stack-Notation).  
[Tokens, Numbers and Strings](https://github.com/boredowl-public/K4/wiki/Tokens).  
[Dictionaries and Words](https://github.com/boredowl-public/K4/wiki/Dictionaries-and-Words).   
[Vocabularies](https://github.com/boredowl-public/K4/wiki/Vocabularies).
[Defining new words](https://github.com/boredowl-public/K4/wiki/Creating-New-Words).  
[String Handling](https://github.com/boredowl-public/K4/wiki/String-Handling).  
[Variables and Constants](https://github.com/boredowl-public/K4/wiki/Variables-and-Constants).  
[Control Structures](https://github.com/boredowl-public/K4/wiki/Control-Structures).    
[Code Frames](https://github.com/boredowl-public/K4/wiki/K4-Frames).   
[Floating Point Numbers](https://github.com/boredowl-public/K4/wiki/Floating-point-numbers)
## Index of words:

### Basic

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`false`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-false) | push false to stack  
|✓[`true`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-true) | push true to stack  
|✓[`(\* .. \*)`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-comment-blocks) |    Comment blocks    
|✓[`impl`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-impl) | push the number of bits in a number in this implementation    

### Arithmetic Operators

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`+`](https://github.com/boredowl-public/K4/wiki/Word--(plus)) | Add the top two stack values
|✓[`-`](https://github.com/boredowl-public/K4/wiki/Word----(minus)) | Subtract the top stack value from the next stack value
|✓[`*`](https://github.com/boredowl-public/K4/wiki/Word---(star)) | Multiply the top two stack values
|✓[`/`](https://github.com/boredowl-public/K4/wiki/Word---(slash)) | Divide the next stack value by the top stack value
|✓[`/%`](https://github.com/boredowl-public/K4/wiki/Word---(slash)(percent)) | Produce the quotient and remainder
|✓[`%`](https://github.com/boredowl-public/K4/wiki/Word---(percent)) | Produce the integer remainder
|✓[`min`](https://github.com/boredowl-public/K4/wiki/Word---min) | Produce the lesser of two stack values
|✓[`max`](https://github.com/boredowl-public/K4/wiki/Word---max) | Produce the greater of two stack values
|✓[`0-`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-0%E2%80%90) | Arithmetically negate the top stack value
|✓[`~`](https://github.com/boredowl-public/K4/wiki/Word---~) | Bitwise invert the top stack value

### Vocabularies, Execution and debug

See [Vocabularies](https://github.com/boredowl-public/K4/wiki/Vocabularies) for namespace, lookup, qualification and vocabulary-switching rules.

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`words`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-words)        | list all the words in the current vocabulary  
|✓[`?vocab`](https://github.com/boredowl-public/K4/wiki/Word---(question_mark)vocab) | Find a vocabulary by a name held in a string
|✓[`vocabs`](https://github.com/boredowl-public/K4/wiki/Word---vocabs) | Print a list of the vocabularies in the system        
|✓[`!vocab`](https://github.com/boredowl-public/K4/wiki/Word---!vocab) | Given a string set the named vocabulary as default       
|✓[`setvocab`](https://github.com/boredowl-public/K4/wiki/Word---setvocab) | Given a token, set the vocabulary as default      
|✓[`$vocab`](https://github.com/boredowl-public/K4/wiki/Word---$vocab) | Create a vocabulary given a string for its name        
|✓[`vocab`](https://github.com/boredowl-public/K4/wiki/Word---vocab) | Create a vocabulary given a token for its name   
|✓[`v>`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-v(greater)) | Push the current vocabulary address to the data stack
|✓[`<v`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-v(less)) | Select the vocabulary whose address is on the data stack
|✓[`include`](https://github.com/boredowl-public/K4/wiki/Word---include) | Execute words from a file       
|✓[`execbuffer`](https://github.com/boredowl-public/K4/wiki/Word---execbuffer) | Execute words from a string    
             
### Console I/O

| Word | Function |
| -------------- | ---------------------------------------------------------- |
| ✓[`input`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-input) | Wait for a line of input from user  
| ✓[`spaces`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-spaces) | print n spaces on console   
| ✓[`space`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-space) | print one space on console   
| ✓[`flush`](https://github.com/boredowl-public/K4/wiki/Word---flush) | flush output to console  
| ✓[`emit`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-emit) | emit a single character  

### Persistent Variables

Persisted variables are described [here](https://github.com/boredowl-public/K4/wiki/Persistent-Variables).   

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|[`presume`](https://github.com/boredowl-public/K4/wiki/Word---presume) | Resume writing persistent values 
|[`ppause`](https://github.com/boredowl-public/K4/wiki/Word---ppause) | Pause writing persistent values, buffer writes only     
|[`pload`](https://github.com/boredowl-public/K4/wiki/Word---pload) | Load all persistent variables for a vocabulary         
| [`psave`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-psave)       

### Floating Point

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`f>`](https://github.com/boredowl-public/K4/wiki/Word---f(greater)) | floating point greater-than  
|✓[`f<`](https://github.com/boredowl-public/K4/wiki/Word---f(less)) | floating point less-than 
|✓[`feq`](https://github.com/boredowl-public/K4/wiki/Word---feq) | floating point equality 
|✓[`fe`](https://github.com/boredowl-public/K4/wiki/Word---fe) | Load the floating point constant 'e' 
|✓[`fln`](https://github.com/boredowl-public/K4/wiki/Word---fln) | Take the floating point natural logarithm            
|✓[`fpow`](https://github.com/boredowl-public/K4/wiki/Word---fpow) | Floating point x^y 
|✓[`fsqrt`](https://github.com/boredowl-public/K4/wiki/Word---fsqrt) | Floating point square root 
|✓[`ftan`](https://github.com/boredowl-public/K4/wiki/Word---ftan) | Floating point tangent function          
|✓[`fcos`](https://github.com/boredowl-public/K4/wiki/Word---fcos) | Floating point cosine function 
|✓[`fsin`](https://github.com/boredowl-public/K4/wiki/Word---fsin) | Floating point sine function          
|✓[`fatan`](https://github.com/boredowl-public/K4/wiki/Word---fatan) | Floating point arctangent function          
|✓[`facos`](https://github.com/boredowl-public/K4/wiki/Word---facos) | Floating point arccosine function 
|✓[`fasin`](https://github.com/boredowl-public/K4/wiki/Word---fasin) | Floating point arcsine function          
|✓[`fpi`](https://github.com/boredowl-public/K4/wiki/Word---fpi) | Load the floating point constant 'pi' 
|✓[`f/`](https://github.com/boredowl-public/K4/wiki/Word---f(slash)) | Floating point division            
|✓[`f*`](https://github.com/boredowl-public/K4/wiki/Word---f(star)) | Floating point multiplication            
|✓[`f-`](https://github.com/boredowl-public/K4/wiki/Word---f(minus)) | Floating point subtraction            
|✓[`f+`](https://github.com/boredowl-public/K4/wiki/Word---f+) | Floating point addition 
|✓[`ftoi`](https://github.com/boredowl-public/K4/wiki/Word---ftoi) | Convert a float to an integer on stack            
|✓[`itof`](https://github.com/boredowl-public/K4/wiki/Word---itof) | Convert an integer to a float on stack 
|✓[`stof`](https://github.com/boredowl-public/K4/wiki/Word---stof) | Parse a string to a float on the stack          
|✓[`.f`](https://github.com/boredowl-public/K4/wiki/Word---(dot)f) | Print the tos as a float with given precision 
|✓[`floats?`](https://github.com/boredowl-public/K4/wiki/Word---floats(question_mark)) | Push true/false if floating point is supported 
|✓[`nan`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-nan) | push true if top of stack is 'NaN'
|✓[`fdo`](https://github.com/boredowl-public/K4/wiki/Word-fdo) | Do loop with floating point index and increment 
|✓[`floop`](https://github.com/boredowl-public/K4/wiki/Word-floop) | End of fdo block, specifying floating point increment 

### Strings

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`&`](https://github.com/boredowl-public/K4/wiki/Word---&) | Suppress automatic dereferencing for the next direct variable
|✓[`slen`](https://github.com/boredowl-public/K4/wiki/Word---slen) | Preserve a string address and push its length, or zero when it is not a string
|✓[`sreplace`](https://github.com/boredowl-public/K4/wiki/Word---sreplace) | Replace occurrences of one string within another
|✓[`strip`](https://github.com/boredowl-public/K4/wiki/Word---strip) | Remove leading and trailing whitespace
|✓[`stoi`](https://github.com/boredowl-public/K4/wiki/Word---stoi) | Parse a string as a K4 integer and report success
|✓[`substr`](https://github.com/boredowl-public/K4/wiki/Word---substr) | Copy a selected substring to `StringBuffer`
|✓[`strloc`](https://github.com/boredowl-public/K4/wiki/Word---strloc) | Find the first occurrence of one string in another
|✓[`strcpy`](https://github.com/boredowl-public/K4/wiki/Word---strcpy) | Copy a string to writable storage
|✓[`strapp`](https://github.com/boredowl-public/K4/wiki/Word---strapp) | Append one string to another
|✓[`strcmpx`](https://github.com/boredowl-public/K4/wiki/Word---strcmpx) | Compare two strings with case sensitivity
|✓[`strcmp`](https://github.com/boredowl-public/K4/wiki/Word---strcmp) | Compare two strings without regard to case
|✓[`strlen`](https://github.com/boredowl-public/K4/wiki/Word---strlen) | Push the length of the string. If not string, throw error 
|✓[`.s`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-.s) | Print a raw string to console. No buffering.   

### Frames

[Code Frames](https://github.com/boredowl-public/K4/wiki/K4-Frames) are a powerful way to encapsulate code and isolate a section of the stack while you operate on it in a defined area. Inside a code frame, you can import arguments (stack values from outside the frame, operate on local values and return values when the frame exits.

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`{`](https://github.com/boredowl-public/K4/wiki/Word---{) | Open a K4 frame with declared arguments and locals
|✓[`}`](https://github.com/boredowl-public/K4/wiki/Word---}) | Close a K4 frame and discard its contents
|✓[`->}`](https://github.com/boredowl-public/K4/wiki/Word----(greater)}) | Close a K4 frame and return selected values
|✓[`#st`](https://github.com/boredowl-public/K4/wiki/Word:-(hash)st) | Store the tos to a frame local variable           
|✓[`#ld`](https://github.com/boredowl-public/K4/wiki/Word:-(hash)ld) | Load a frame local variable to the tos 
|✓[`()`](https://github.com/boredowl-public/K4/wiki/Word---()) | Load a frame argument to the tos            
|✓[`{?`](https://github.com/boredowl-public/K4/wiki/Word---{(question_mark)) | Print the current frame's arguments and locals

### Blocks

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`blkwr`](https://github.com/boredowl-public/K4/wiki/Word---blkwr) | Write the block buffer to a given block         
|[`blkrd`](https://github.com/boredowl-public/K4/wiki/Word---blkrd) | Read (and optionally execute) the block buffer from a given block         
|[`blk&`](https://github.com/boredowl-public/K4/wiki/Word---blk&) | Push the address of the block buffer          
|[`blkcl`](https://github.com/boredowl-public/K4/wiki/Word---blkcl) | Close the currently opened block file         
|[`blkcr`](https://github.com/boredowl-public/K4/wiki/Word---blkcr) | Create a block file         
|[`blkop`](https://github.com/boredowl-public/K4/wiki/Word---blkop) | Given a string, open a block file   
|✓[`blksz`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-blksz) | Reports the size of the block buffer and the length of block lines   
|✓[`blkx`](https://github.com/boredowl-public/K4/wiki/Word---blkx) | Executes the text in the block buffer

### Interrupts

See: [K4 Interrupts](https://github.com/boredowl-public/K4/wiki/K4-Interrupts) for an explanation of interrupts in K4 systems.
        
| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`interrupt`](https://github.com/boredowl-public/K4/wiki/Word---interrupt) | Fire an interrupt for given vector     
|✓[`ienable`](https://github.com/boredowl-public/K4/wiki/Word---ienable) | Enable/Disable interrupts for a specific vector       
|✓[`vector`](https://github.com/boredowl-public/K4/wiki/Word---vector) | Direct a specific vector to run a word      
|✓[`listint`](https://github.com/boredowl-public/K4/wiki/Word---listint) | List all vectored interrupts      
|✓[`nop`](https://github.com/boredowl-public/K4/wiki/Word---nop) | No-operation word 

### Signals

See: [Signals](https://github.com/boredowl-public/K4/wiki/Signals) for packet formats, mailbox behaviour and examples.

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`signal`](https://github.com/boredowl-public/K4/wiki/Word---signal) | Broadcast an application signal
|✓[`tsignal`](https://github.com/boredowl-public/K4/wiki/Word---tsignal) | Send an application signal to a logical address
|✓[`signal?`](https://github.com/boredowl-public/K4/wiki/Word---signal(question_mark)) | Report whether an application signal is pending
|✓[`signal@`](https://github.com/boredowl-public/K4/wiki/Word---signal@) | Peek at the oldest application signal without consuming it
|✓[`signal-`](https://github.com/boredowl-public/K4/wiki/Word---signal%E2%80%90%28minus%29) | Consume the application signal most recently returned by `signal@`

### Variables

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`$variable`](https://github.com/boredowl-public/K4/wiki/Word---$variable) | Create a word to act as a variable. The name of the word comes from a string     
|✓[`variable`](https://github.com/boredowl-public/K4/wiki/Word---variable) | Create a word to act as a variable      
|✓[`constant`](https://github.com/boredowl-public/K4/wiki/Word---constant) | Create a word with a constant value      
|✓[`?flags`](https://github.com/boredowl-public/K4/wiki/Word---(question_mark)flags) | Preserve a word address and push its flags byte
|✓[`flags`](https://github.com/boredowl-public/K4/wiki/Word---flags) | Replace, set, clear, or toggle a word's flag bits

### Files

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|[`closew`](https://github.com/boredowl-public/K4/wiki/Word---closew) | Closes a write file with a given file descriptor        
|[`closer`](https://github.com/boredowl-public/K4/wiki/Word---closer) | Closes a read file with a given file descriptor        
|[`write`](https://github.com/boredowl-public/K4/wiki/Word---write) | Write bytes from address to file         
|[`readn`](https://github.com/boredowl-public/K4/wiki/Word---readn) | Read n bytes into memory         
|[`readd`](https://github.com/boredowl-public/K4/wiki/Word---readd) | Read bytes up to delimiter or size into memory          
|[`openw`](https://github.com/boredowl-public/K4/wiki/Word---openw) | Open a file for writing         
|[`openr`](https://github.com/boredowl-public/K4/wiki/Word---openr) | Open a file for reading         
|[`file?`](https://github.com/boredowl-public/K4/wiki/Word---file(question_mark)) | Push true if system supports file operations         
|[`filesys?`](https://github.com/boredowl-public/K4/wiki/Word---filesys(question_mark)) | Push true if a file system is mounted \\(eg SD card\\) 

### Utility

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`random`](https://github.com/boredowl-public/K4/wiki/Word---random) | Generate a random number over the integer range available 

### Time Keeping

[Timekeeping in K4](https://github.com/boredowl-public/K4/wiki/Timekeeping-in-K4)

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|[`now`](https://github.com/boredowl-public/K4/wiki/Word---now) | Push the current time as a unix epoch time (in seconds or milliseconds)        
|[`daysec`](https://github.com/boredowl-public/K4/wiki/Word---daysec) | Push a number between 0 and 86399 which is the second of the day        
|[`epoch`](https://github.com/boredowl-public/K4/wiki/Word---epoch) | The Unix epoch time in seconds for a time string

### Memory referencing and Console I/O

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`red`](https://github.com/boredowl-public/K4/wiki/Word---red) | Output from . words is redirected to the OutputBuffer           
|✓[`*>`](https://github.com/boredowl-public/K4/wiki/Word---*(greater)) | Push the address of the OutputBuffer   
|✓[`.*`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-.*) | Format the OutputBuffer (leading/trailing characters, justification and width) and print         
|✓[`$hist`](https://github.com/boredowl-public/K4/wiki/Word---$hist) | Prints the command line history         
|✓[`$cmd`](https://github.com/boredowl-public/K4/wiki/Word---$cmd) | The nth element in command history is put in StringBuffer          
|✓[`$@`](https://github.com/boredowl-public/K4/wiki/Word---$@) | Copy a recognised string into StringBuffer
|✓[`$!`](https://github.com/boredowl-public/K4/wiki/Word---$!) | Copy StringBuffer into recognised writable string storage
|✓[`$>`](https://github.com/boredowl-public/K4/wiki/Word---$(greater)) | Push the address of StringBuffer
|✓[`MAXSTR`](https://github.com/boredowl-public/K4/wiki/Word---MAXSTR) | Push the size of the largest string to be stored in either the StringBuffer or OutputBuffer         
|[`!->`](https://github.com/boredowl-public/K4/wiki/Word---!-(greater)) | Given an address, copy string to StringBuffer, bypassing address checking           
|[`->`](https://github.com/boredowl-public/K4/wiki/Word----(greater)) | Given an address, copy string to StringBuffer            
|✓[`]c`](https://github.com/boredowl-public/K4/wiki/Word---]c) | Calculate the offset in bytes from an address. For character array indexing            
|✓[`]`](https://github.com/boredowl-public/K4/wiki/Word---]) | Calculate the offset in numbers from an address. For integer/float array indexing             
|✓[`<<n`](https://github.com/boredowl-public/K4/wiki/Word---(less)(less)n) | Shift a K4 integer left by a supplied bit count
|✓[`>>n`](https://github.com/boredowl-public/K4/wiki/Word---(greater)(greater)n) | Shift a K4 integer right by a supplied bit count
|✓[`<<`](https://github.com/boredowl-public/K4/wiki/Word---(less)(less)) | Shift a K4 integer left by one bit
|✓[`>>`](https://github.com/boredowl-public/K4/wiki/Word---(greater)(greater)) | Shift a K4 integer right by one bit
|✓[`1-`](https://github.com/boredowl-public/K4/wiki/Word---1-(minus)) | Decrement variable           
|✓[`1+`](https://github.com/boredowl-public/K4/wiki/Word---1-(plus)) | Increment variable           
|✓[`forget`](https://github.com/boredowl-public/K4/wiki/Word---forget) | Remove a word and all later volatile dictionary allocations
|✓[`longdump`](https://github.com/boredowl-public/K4/wiki/Word---longdump) | Display native K4 cells from an address
|✓[`hexdump`](https://github.com/boredowl-public/K4/wiki/Word---hexdump) | Display bytes in hexadecimal from an address
|✓[`type`](https://github.com/boredowl-public/K4/wiki/Word---type) | Given an address, print a null terminated string from that address          

### Dictionary

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`'`](https://github.com/boredowl-public/K4/wiki/Word---(tick)) | Push the parameter-field address of the next named word
|✓[`''`](https://github.com/boredowl-public/K4/wiki/Word-'') | Convert a word-header address to its parameter-field address
|✓[`allotable`](https://github.com/boredowl-public/K4/wiki/Word---allotable) | Push the available space in the dictionary \\(in bytes\\)     
|[`,`](https://github.com/boredowl-public/K4/wiki/Word---,) | Extend an existing word with a new value             
|[`allotn`](https://github.com/boredowl-public/K4/wiki/Word---allotn) | Allocate n numbers after the most recently created word        
|[`allotc`](https://github.com/boredowl-public/K4/wiki/Word---allotc) | Allocate c bytes after the most recently created word        
|[`create`](https://github.com/boredowl-public/K4/wiki/Word---create) | Create a word        
|[`quit`](https://github.com/boredowl-public/K4/wiki/Word---quit) | Clear the return stack          

### Control Structures

Refer to the [Control Structures](https://github.com/boredowl-public/K4/wiki/Control-Structures) discussion for comprehensive information.
  
| Word | Function |
| -------------- | ---------------------------------------------------------- |
|[`leave`](https://github.com/boredowl-public/K4/wiki/Word---leave) | exits a loop         
|[`repeat`](https://github.com/boredowl-public/K4/wiki/Word---repeat) | End of begin .. while .. repeat block        
|[`while`](https://github.com/boredowl-public/K4/wiki/Word---while) | begins a loop and continues while a condition is true         
|[`until`](https://github.com/boredowl-public/K4/wiki/Word---until) | match a 'begin' word. Loops until 'true' on tos         
|[`begin`](https://github.com/boredowl-public/K4/wiki/Word---begin) | begin a loop         
|[`abort`](https://github.com/boredowl-public/K4/wiki/Word---abort) | Clear the return and normal stack         
|[`-J`](https://github.com/boredowl-public/K4/wiki/Word----J) | Push the limit-index of outer loop            
|[`-I`](https://github.com/boredowl-public/K4/wiki/Word----I) | Push the limit-index of inner loop            
|[`J`](https://github.com/boredowl-public/K4/wiki/Word---J) | Push a copy of the next outermost loop             
|[`I`](https://github.com/boredowl-public/K4/wiki/Word---I) | Push a copy of the nearest loop variable             
|[`loop+`](https://github.com/boredowl-public/K4/wiki/Word---loop+) | Add value to return stack and return to nearest do word         
|[`loop`](https://github.com/boredowl-public/K4/wiki/Word---loop) | Increment return stack and return to nearest do word          
|[`do`](https://github.com/boredowl-public/K4/wiki/Word---do) | Check that the return stack has not exceeded limit and execute block            
|[`else`](https://github.com/boredowl-public/K4/wiki/Word---else) | Breaks an if word block, code executes if if was false          
|[`then`](https://github.com/boredowl-public/K4/wiki/Word---then) | Ends an if, ifnz, ifz word block          
|[`ifnz`](https://github.com/boredowl-public/K4/wiki/Word---ifnz) | If the tos is not 0, executes code conditionally          
|[`ifz`](https://github.com/boredowl-public/K4/wiki/Word---ifz) | If the tos is 0, executes code conditionally           
|✓[`zz`](https://github.com/boredowl-public/K4/wiki/Word---zz) | Push zero; also used internally by compiled `ifz` and `ifnz`
|✓[`if`](https://github.com/boredowl-public/K4/wiki/Word---if) | Using a boolean, executes code conditionally            
|✓[`zero`](https://github.com/boredowl-public/K4/wiki/Word---zero) | Convert numeric values to boolean          

### Boolean and Logical manipulation
  
| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`not`](https://github.com/boredowl-public/K4/wiki/Word---not) | Boolean negate true \\<-\\> false           
|✓[`xor`](https://github.com/boredowl-public/K4/wiki/Word---xor) | Logical bitwise xor           
|✓[`or`](https://github.com/boredowl-public/K4/wiki/Word---or) | Logical/Boolean bitwise or            
|✓[`and`](https://github.com/boredowl-public/K4/wiki/Word---and) | Logical/Boolean bitwise and      
|✓[`bit+`](https://github.com/boredowl-public/K4/wiki/Word---bitset) | Set a zero-based bit in a K4 integer
|✓[`bit-`](https://github.com/boredowl-public/K4/wiki/Word---bitclr) | Clear a zero-based bit in a K4 integer
|✓[`bit~`](https://github.com/boredowl-public/K4/wiki/Word---bittgl) | Toggle a zero-based bit in a K4 integer
|✓[`=`](https://github.com/boredowl-public/K4/wiki/Word---=) | Integer comparison             
|✓[`>`](https://github.com/boredowl-public/K4/wiki/Word---(greater)) | Integer greater than             
|✓[`<`](https://github.com/boredowl-public/K4/wiki/Word---(less)) | Integer less than             
|✓[`!c`](https://github.com/boredowl-public/K4/wiki/Word---!c) | Store a byte at address            
|✓[`@c`](https://github.com/boredowl-public/K4/wiki/Word---@c) | Fetch a byte from address            
|✓[`!`](https://github.com/boredowl-public/K4/wiki/Word---!) | Store a number at address             
|✓[`store`](https://github.com/boredowl-public/K4/wiki/Word---store) | Store a number at address         
|✓[`@`](https://github.com/boredowl-public/K4/wiki/Word---@) | Fetch a number from address             
|✓[`fetch`](https://github.com/boredowl-public/K4/wiki/Word---fetch) | Fetch a number from address         
|✓[`lookup`](https://github.com/boredowl-public/K4/wiki/Word---lookup) | Lookup a word given a string value        
|[`execute`](https://github.com/boredowl-public/K4/wiki/Word---execute) | Execute the word addressed by the tos       
|[`ident`](https://github.com/boredowl-public/K4/wiki/Word---ident) | Given and address, print the data at that address as a word identifier         
|[`follow`](https://github.com/boredowl-public/K4/wiki/Word---follow) | Given the address of a word, push address of next word in dictionary        
|[`addr`](https://github.com/boredowl-public/K4/wiki/Word---addr) | Puts the address of a word given by the next token on tos          

### System

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`wordd`](https://github.com/boredowl-public/K4/wiki/Word---wordd) | Print the internal dictionary representation of a named word
|✓[`execd`](https://github.com/boredowl-public/K4/wiki/Word---execd) | Print execution diagnostics for a named word
|✓[`exit`](https://github.com/boredowl-public/K4/wiki/Word---exit) | Request platform-defined K4 termination or system reset

### Stack Manipulation

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`stack`](https://github.com/boredowl-public/K4/wiki/Word---stack) | Print the stack        
|[`rstack`](https://github.com/boredowl-public/K4/wiki/Word---rstack) | Print the return stack        
|[`clear`](https://github.com/boredowl-public/K4/wiki/Word---clear) | Clear the stack         
|[`roll`](https://github.com/boredowl-public/K4/wiki/Word---roll) | Rotate the nth \\(from tos\\) element to tos \\(n\\>1\\)          
|[`pick`](https://github.com/boredowl-public/K4/wiki/Word---pick) | Duplicate the nth item down the stack          
|[`rot`](https://github.com/boredowl-public/K4/wiki/Word---rot) | Rotate the top 3 numbers on the stack bringing the third to the top           
|✓[`over`](https://github.com/boredowl-public/K4/wiki/Word---over) | Duplicate the second item on the stack to tos          
|[`drop`](https://github.com/boredowl-public/K4/wiki/Word---drop) | Pop tos and discard          
|✓[`swap`](https://github.com/boredowl-public/K4/wiki/Word---swap) | Swap tos and tos-1          
|✓[`dup`](https://github.com/boredowl-public/K4/wiki/Word---dup) | Duplicate tos           
|[`r@`](https://github.com/boredowl-public/K4/wiki/Word---r@) | Push value on top of return stack to stack \\(no pop\\)            
|[`r<`](https://github.com/boredowl-public/K4/wiki/Word---r(less)) | Pop return stack, push stack            
|[`>r`](https://github.com/boredowl-public/K4/wiki/Word---(greater)r) | Push tos to return stack            
|✓[`.?`](https://github.com/boredowl-public/K4/wiki/Word---(dot)(question_mark)) | Print tos as boolean \\(true/false\\)            
|✓[`..d`](https://github.com/boredowl-public/K4/wiki/Word---(dot)(dot)d) | Duplicate and print tos as decimal number           
|✓[`..x`](https://github.com/boredowl-public/K4/wiki/Word---(dot)(dot)x) | Duplicate and print tos as hexadecimal number           
|[`..`](https://github.com/boredowl-public/K4/wiki/Word---(dot)(dot)) | Duplicate and print tos            
|[`.d`](https://github.com/boredowl-public/K4/wiki/Word---(dot)d) | Print tos as decimal number            
|✓[`.x`](https://github.com/boredowl-public/K4/wiki/Word---(dot)x) | Print tos as hexadecimal number           
|✓[`.`](https://github.com/boredowl-public/K4/wiki/Word---(dot)) | Print tos         
|✓[`"?`](https://github.com/boredowl-public/K4/wiki/Word---(double_quote)(question_mark)) | Push true if object addressed on tos is a string          
|✓[`."`](https://github.com/boredowl-public/K4/wiki/Word---(dot)(double_quote)) | Start a string value          
|✓[`;`](https://github.com/boredowl-public/K4/wiki/Word---;) | End compilation          
|✓[`-:`](https://github.com/boredowl-public/K4/wiki/Word----(colon)) | Decompile a word          
|✓[`:`](https://github.com/boredowl-public/K4/wiki/Word---(colon)) | Start compiling a word            
|✓[`state`](https://github.com/boredowl-public/K4/wiki/Word---state) | Push the current K4 compile and deferred-state flags
