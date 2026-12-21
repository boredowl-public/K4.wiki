[μEDDIE system words](https://github.com/boredowl-public/K4/wiki/muEDDIE-System-Words)

[Uniprobe system words](https://github.com/boredowl-public/K4/wiki/Uniprobe-System-Words)

[J4 Index of words](https://github.com/boredowl-public/K4/wiki/J4-Index-of-words) | **K4 Index of words**

### Welcome to the K4 wiki!

This wiki provides an on-line reference for the K4 language and operating system

## K4 vs J4.  

"K4" is the embedded version of the language used on EDDIE hubs and probes. It understands integer, boolean, float, string as native types. It doesn't provide any complex types (arrays, lists etc) unless you extending its dictionary.

"J4" is the Java implementation of the language, used in the KAT desktop for automation and dashboard management. It supports the same native types as K4 (except that all numbers are floats). However the type of an object in J4 is carried with the object and use of an object where type semantics are important will cause an error.

## Language Topics

[Tasks: fork, coordination and worked example](https://github.com/boredowl-public/K4/wiki/K4-Tasks).

[Exceptions](https://github.com/boredowl-public/K4/wiki/K4-Exceptions).


[Stacks and Stack Notation](https://github.com/boredowl-public/K4/wiki/The-Stack-and-Stack-Notation).  
[Tokens, Numbers and Strings](https://github.com/boredowl-public/K4/wiki/Tokens).  
[Dictionaries and Words](https://github.com/boredowl-public/K4/wiki/Dictionaries-and-Words).   
[Vocabularies](https://github.com/boredowl-public/K4/wiki/Vocabularies).   
[Defining new words](https://github.com/boredowl-public/K4/wiki/Creating-New-Words).  
[Classes](https://github.com/boredowl-public/K4/wiki/K4-Classes).
[String Handling](https://github.com/boredowl-public/K4/wiki/String-Handling).  
[Variables and Constants](https://github.com/boredowl-public/K4/wiki/Variables-and-Constants).  
[Control Structures](https://github.com/boredowl-public/K4/wiki/Control-Structures).    
[Code Frames](https://github.com/boredowl-public/K4/wiki/K4-Frames).   

Frames support [named arguments and locals](K4-Frames#named-arguments-and-locals) with `arg`, `local` and `|name`; numeric counts and indices remain available.

[Floating Point Numbers](https://github.com/boredowl-public/K4/wiki/Floating-point-numbers)
## Index of words:

### Tasks and coordination

See [K4 tasks](https://github.com/boredowl-public/K4/wiki/K4-Tasks) for an explanation and worked example.

| Word | Stack effect |
| --- | --- |
| [`fork`](https://github.com/boredowl-public/K4/wiki/Word---fork) | `( arg1 ... argN n priority xt -- pid )` |
| [`kill`](https://github.com/boredowl-public/K4/wiki/Word---kill) | `( pid -- )` |
| [`?alive`](https://github.com/boredowl-public/K4/wiki/Word---(question_mark)alive) | `( pid -- flag )` |
| [`ps`](https://github.com/boredowl-public/K4/wiki/Word---ps) | `( -- )` |
| [`send`](https://github.com/boredowl-public/K4/wiki/Word---send) | `( pid signal-number -- )` |
| [`trap`](https://github.com/boredowl-public/K4/wiki/Word---trap) | `( xt signal-number -- )` |
| [`contexts`](https://github.com/boredowl-public/K4/wiki/Word---contexts) | `( -- n )` |
| [`pause`](https://github.com/boredowl-public/K4/wiki/Word---pause) | `( -- )` |
| [`lock`](https://github.com/boredowl-public/K4/wiki/Word---lock) | `( address -- )` |
| [`try-lock`](https://github.com/boredowl-public/K4/wiki/Word---try-lock) | `( address -- flag )` |
| [`unlock`](https://github.com/boredowl-public/K4/wiki/Word---unlock) | `( address -- )` |

### Exceptions

| Word | Function |
| --- | --- |
| [`try`](https://github.com/boredowl-public/K4/wiki/Word---try) | Begin a protected body |
| [`catch`](https://github.com/boredowl-public/K4/wiki/Word---catch) | Handle an exception with its code on the restored stack |
| [`endtry`](https://github.com/boredowl-public/K4/wiki/Word---endtry) | Close a try/catch structure |
| [`throw`](https://github.com/boredowl-public/K4/wiki/Word---throw) | Raise a non-zero exception code; zero does nothing |
| [`errmsg`](https://github.com/boredowl-public/K4/wiki/Word---errmsg) | Push the failure message as a string address |

### Basic

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`false`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-false) | push false to stack  
|✓[`true`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-true) | push true to stack  
|✓[`(\* .. \*)`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-comment-blocks) |    Comment blocks    
|✓[`impl`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-impl) | push the number of bits in a number in this implementation    

### [Binary memory access](Binary-data-and-bit-fields)

| Word | Function |
| --- | --- |
|✓[`@u8`](Word---@u8) | Fetch an unsigned 8-bit value
|✓[`@s8`](Word---@s8) | Fetch a signed 8-bit value
|✓[`@s16`](Word---@s16) | Fetch a signed 16-bit value in little-endian order
|✓[`@16be`](Word---@16be) | Fetch an unsigned 16-bit value in big-endian order
|✓[`@s16be`](Word---@s16be) | Fetch a signed 16-bit value in big-endian order
|✓[`@24`](Word---@24) | Fetch an unsigned 24-bit value in little-endian order
|✓[`@24be`](Word---@24be) | Fetch an unsigned 24-bit value in big-endian order
|✓[`!16be`](Word---!16be) | Store the low 16 bits in big-endian order
|✓[`!24`](Word---!24) | Store the low 24 bits in little-endian order
|✓[`!24be`](Word---!24be) | Store the low 24 bits in big-endian order

### [Bit fields and byte order](Binary-data-and-bit-fields)

| Word | Function |
| --- | --- |
|✓[`signextend`](Word---signextend) | Interpret the low width bits as a signed integer
|✓[`bits`](Word---bits) | Extract an unsigned field
|✓[`sbits`](Word---sbits) | Extract a signed field
|✓[`swap16`](Word---swap16) | Reverse the low two bytes
|✓[`swap32`](Word---swap32) | Reverse the low four bytes

### [I²C registers](I2C-register-access)

| Word | Function |
| --- | --- |
|✓[`iic@8`](Word---iic@8) | Read an unsigned 8-bit register on controller 1
|✓[`iic2@8`](Word---iic2@8) | Read an unsigned 8-bit register on pocketEDDIE controller 2
|✓[`iic@16`](Word---iic@16) | Read an unsigned 16-bit register on controller 1
|✓[`iic2@16`](Word---iic2@16) | Read an unsigned 16-bit register on pocketEDDIE controller 2
|✓[`iic@16be`](Word---iic@16be) | Read an unsigned 16-bit register on controller 1
|✓[`iic2@16be`](Word---iic2@16be) | Read an unsigned 16-bit register on pocketEDDIE controller 2
|✓[`iic!8`](Word---iic!8) | Write a 8-bit register on controller 1
|✓[`iic2!8`](Word---iic2!8) | Write a 8-bit register on pocketEDDIE controller 2
|✓[`iic!16`](Word---iic!16) | Write a 16-bit register on controller 1
|✓[`iic2!16`](Word---iic2!16) | Write a 16-bit register on pocketEDDIE controller 2
|✓[`iic!16be`](Word---iic!16be) | Write a 16-bit register on controller 1
|✓[`iic2!16be`](Word---iic2!16be) | Write a 16-bit register on pocketEDDIE controller 2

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
|✓[`*/`](https://github.com/boredowl-public/K4/wiki/Word---(star)(slash)) | Divide a full-width product by a signed divisor
|✓[`*>>`](https://github.com/boredowl-public/K4/wiki/Word---(star)(greater)(greater)) | Multiply and shift right by n bits
|✓[`*>>r`](https://github.com/boredowl-public/K4/wiki/Word---(star)(greater)(greater)r) | Multiply and shift with rounding to nearest
|✓[`sqr`](https://github.com/boredowl-public/K4/wiki/Word---sqr) | Square a signed cell
|✓[`sqr>>`](https://github.com/boredowl-public/K4/wiki/Word---sqr(greater)(greater)) | Square and shift the full product right
|✓[`clamp`](https://github.com/boredowl-public/K4/wiki/Word---clamp) | Limit a signed value to an inclusive interval
|✓[`0-`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-0%E2%80%90) | Arithmetically negate the top stack value
|✓[`~`](https://github.com/boredowl-public/K4/wiki/Word---~) | Bitwise invert the top stack value
|✓[`<<`](https://github.com/boredowl-public/K4/wiki/Word---(less)(less)) | Shift a K4 integer left by one bit
|✓[`>>`](https://github.com/boredowl-public/K4/wiki/Word---(greater)(greater)) | Shift a K4 integer right by one bit
|✓[`<<n`](https://github.com/boredowl-public/K4/wiki/Word---(less)(less)n) | Shift a K4 integer left by a supplied bit count
|✓[`>>n`](https://github.com/boredowl-public/K4/wiki/Word---(greater)(greater)n) | Shift a K4 integer right by a supplied bit count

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
|✓[`.`](https://github.com/boredowl-public/K4/wiki/Word---(dot)) | Print tos
|✓[`.?`](https://github.com/boredowl-public/K4/wiki/Word---(dot)(question_mark)) | Print tos as boolean \\(true/false\\)
|✓[`.d`](https://github.com/boredowl-public/K4/wiki/Word---(dot)d) | Print tos as decimal number
|✓[`.x`](https://github.com/boredowl-public/K4/wiki/Word---(dot)x) | Print tos as hexadecimal number
|✓[`..`](https://github.com/boredowl-public/K4/wiki/Word---(dot)(dot)) | Duplicate and print tos
|✓[`..d`](https://github.com/boredowl-public/K4/wiki/Word---(dot)(dot)d) | Duplicate and print tos as decimal number
|✓[`..x`](https://github.com/boredowl-public/K4/wiki/Word---(dot)(dot)x) | Duplicate and print tos as hexadecimal number
|✓[`.s`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-.s) | Print a raw string to console without buffering
|✓[`.*`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-.*) | Format and print the OutputBuffer
|✓[`."`](https://github.com/boredowl-public/K4/wiki/Word---(dot)(double_quote)) | Start a string value
|✓[`hexdump`](https://github.com/boredowl-public/K4/wiki/Word---hexdump) | Display bytes in hexadecimal from an address
|✓[`longdump`](https://github.com/boredowl-public/K4/wiki/Word---longdump) | Display native K4 cells from an address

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
|✓[`"?`](https://github.com/boredowl-public/K4/wiki/Word---(double_quote)(question_mark)) | Push true if the object addressed on tos is a string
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
|✓[`type`](https://github.com/boredowl-public/K4/wiki/Word---type) | Print null-terminated text from an unchecked address

### Frames

[Code Frames](https://github.com/boredowl-public/K4/wiki/K4-Frames) are a powerful way to encapsulate code and isolate a section of the stack while you operate on it in a defined area. Inside a code frame, you can import arguments (stack values from outside the frame, operate on local values and return values when the frame exits.

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`{`](https://github.com/boredowl-public/K4/wiki/Word---{) | Open a K4 frame with declared arguments and locals
|✓[`}`](https://github.com/boredowl-public/K4/wiki/Word---}) | Close a K4 frame and discard its contents
|✓[`->}`](https://github.com/boredowl-public/K4/wiki/Word----(greater)}) | Close a K4 frame and return selected values
| [`arg`](Word%E2%80%90%E2%80%90%E2%80%90arg) | Name the arguments of the next frame |
| [`local`](Word%E2%80%90%E2%80%90%E2%80%90local) | Name its local slots; use `#ld`/`#st` to access values |
|✓[`#st`](https://github.com/boredowl-public/K4/wiki/Word:-(hash)st) | Store the tos to a frame local variable           
|✓[`#ld`](https://github.com/boredowl-public/K4/wiki/Word:-(hash)ld) | Load a frame local variable to the tos 
|✓[`()`](https://github.com/boredowl-public/K4/wiki/Word---()) | Load a frame argument to the tos            
|✓[`{?`](https://github.com/boredowl-public/K4/wiki/Word---{(question_mark)) | Print the current frame's arguments and locals

### Blocks

Block operations use the platform-owned BlockBuffer described under [System Buffers](#system-buffers). [`blk&`](https://github.com/boredowl-public/K4/wiki/Word---blk&) exposes its address; the other block words load, save, size, or execute its contents.

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`blkwr`](https://github.com/boredowl-public/K4/wiki/Word---blkwr) | Write the block buffer to a given block         
|✓[`blkrd`](https://github.com/boredowl-public/K4/wiki/Word---blkrd) | Read a block into BlockBuffer and optionally execute a consecutive block chain
|✓[`blk&`](https://github.com/boredowl-public/K4/wiki/Word---blk&) | Push the address of the platform-owned BlockBuffer
|[`blkcl`](https://github.com/boredowl-public/K4/wiki/Word---blkcl) | Close the currently opened block file         
|[`blkcr`](https://github.com/boredowl-public/K4/wiki/Word---blkcr) | Create a block file         
|[`blkop`](https://github.com/boredowl-public/K4/wiki/Word---blkop) | Given a string, open a block file   
|✓[`blksz`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-blksz) | Reports the size of the block buffer and the length of block lines   
|✓[`blkx`](https://github.com/boredowl-public/K4/wiki/Word---blkx) | Executes the text in the block buffer

### Interrupts

See: [K4 Interrupts](https://github.com/boredowl-public/K4/wiki/K4-Interrupts) for an explanation of interrupts in K4 systems.

Standard K4 supports 32 vectors (`0x00`–`0x1F`). In the shared EDDIE runtime, received application signals `0x8080`–`0x81FF` select vectors `0x08`–`0x1F` in groups of 16: `0x808x` → `0x08`, through `0x81Fx` → `0x1F`, where `x` is `0`–`F`. A group without an assigned, enabled handler falls back to vector `3`; other application signals also use vector `3`. See [signal-triggered interrupts](https://github.com/boredowl-public/K4/wiki/K4-Interrupts#interrupts-fired-by-received-signals) for the mapping, fallback rules and handler example.
        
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
|✓[`signal@`](https://github.com/boredowl-public/K4/wiki/Word---signal@) | Claim the oldest application signal without consuming it
|✓[`signal-`](https://github.com/boredowl-public/K4/wiki/Word---signal%E2%80%90%28minus%29) | Consume the application signal most recently returned by `signal@`

### Variables

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`$variable`](https://github.com/boredowl-public/K4/wiki/Word---$variable) | Create a word to act as a variable. The name of the word comes from a string     
|✓[`variable`](https://github.com/boredowl-public/K4/wiki/Word---variable) | Create a word to act as a variable      
|✓[`constant`](https://github.com/boredowl-public/K4/wiki/Word---constant) | Create a word with a constant value      
|✓[`?flags`](https://github.com/boredowl-public/K4/wiki/Word---(question_mark)flags) | Preserve a word address and push its flags byte
|✓[`flags`](https://github.com/boredowl-public/K4/wiki/Word---flags) | Replace, set, clear, or toggle a word's flag bits
|✓[`1+`](https://github.com/boredowl-public/K4/wiki/Word---1-(plus)) | Increment a stored native integer and push its new value
|✓[`1-`](https://github.com/boredowl-public/K4/wiki/Word---1--(minus)) | Decrement a stored native integer and push its new value

### Files

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`closew`](https://github.com/boredowl-public/K4/wiki/Word---closew) | Closes a write file with a given file descriptor        
|✓[`closer`](https://github.com/boredowl-public/K4/wiki/Word---closer) | Closes a read file with a given file descriptor        
|✓[`write`](https://github.com/boredowl-public/K4/wiki/Word---write) | Write bytes from address to file         
|✓[`readn`](https://github.com/boredowl-public/K4/wiki/Word---readn) | Read n bytes into memory         
|✓[`readd`](https://github.com/boredowl-public/K4/wiki/Word---readd) | Read bytes up to delimiter or size into memory          
|✓[`openw`](https://github.com/boredowl-public/K4/wiki/Word---openw) | Open a file for writing         
|✓[`openr`](https://github.com/boredowl-public/K4/wiki/Word---openr) | Open a file for reading         
|✓[`filesys?`](https://github.com/boredowl-public/K4/wiki/Word---filesys(question_mark)) | Report whether the current platform provides filesystem operations
|✓[`file?`](https://github.com/boredowl-public/K4/wiki/Word---file(question_mark)) | Test whether a supplied filesystem path exists

### Utility

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`random`](https://github.com/boredowl-public/K4/wiki/Word---random) | Generate a random number over the integer range available 

### Time Keeping

[Timekeeping in K4](https://github.com/boredowl-public/K4/wiki/Timekeeping-in-K4)

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`time?`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-time%3F) | Report whether this K4 implementation includes timekeeping
|✓[`now`](https://github.com/boredowl-public/K4/wiki/Word---now) | Push the current Unix epoch time in seconds or milliseconds
|✓[`daysec`](https://github.com/boredowl-public/K4/wiki/Word---daysec) | Convert a validated time string to the second of the day, from 0 through 86399
|[`epoch`](https://github.com/boredowl-public/K4/wiki/Word---epoch) | The Unix epoch time in seconds for a time string
|[`tz`](https://github.com/boredowl-public/K4/wiki/Word---tz) | Reserved for setting the timezone or minute offset; currently unimplemented
|[`toffs`](https://github.com/boredowl-public/K4/wiki/Word---toffs) | Reserved for reporting the GMT offset with POSIX polarity; currently unimplemented

### System Buffers

K4 provides shared working buffers whose contents may be replaced by later operations:

- **StringBuffer** is the general string workspace used by string literals, string-processing results, and words such as `$>`, `$@`, and `$!`.
- **InputBuffer** is a ring of input lines retained as command history. `$hist` displays that history and `$cmd` copies a selected entry into StringBuffer.
- **OutputBuffer** receives formatted output after `red`; `*>` exposes its address and `.*` formats and emits its contents.
- **BlockBuffer** is platform-owned working storage for block I/O and execution. [`blk&`](https://github.com/boredowl-public/K4/wiki/Word---blk&) exposes its address, while the [Blocks](#blocks) section contains the words that operate on it.

StringBuffer, InputBuffer, and OutputBuffer are bounded by the implementation's maximum string size reported by `MAXSTR`. BlockBuffer has its own size and line length reported by `blksz`.

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`red`](https://github.com/boredowl-public/K4/wiki/Word---red) | Output from . words is redirected to the OutputBuffer           
|✓[`*>`](https://github.com/boredowl-public/K4/wiki/Word---*(greater)) | Push the address of the OutputBuffer   
|✓[`$@`](https://github.com/boredowl-public/K4/wiki/Word---$@) | Copy a recognised string into StringBuffer
|✓[`$!`](https://github.com/boredowl-public/K4/wiki/Word---$!) | Copy StringBuffer into recognised writable string storage
|✓[`$>`](https://github.com/boredowl-public/K4/wiki/Word---$(greater)) | Push the address of StringBuffer
|✓[`MAXSTR`](https://github.com/boredowl-public/K4/wiki/Word---MAXSTR) | Push the size of the largest string to be stored in either the StringBuffer or OutputBuffer         
|✓[`!->`](https://github.com/boredowl-public/K4/wiki/Word---!-(greater)) | Copy unchecked source bytes into StringBuffer
|✓[`->`](https://github.com/boredowl-public/K4/wiki/Word----(greater)) | Copy a recognised K4 string into StringBuffer
|✓[`[c]`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-%5Bc%5D) | Calculate the offset in bytes from an address. For character array indexing            
|✓[`[]`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-%5B%5D) | Calculate the offset in numbers from an address. For integer/float array indexing             

### Dictionary

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`'`](https://github.com/boredowl-public/K4/wiki/Word---(tick)) | Push the parameter-field address of the next named word
|✓[`''`](https://github.com/boredowl-public/K4/wiki/Word-'') | Convert a word-header address to its parameter-field address
|✓[`addr`](https://github.com/boredowl-public/K4/wiki/Word---addr) | Push the dictionary-header address of the next named word
|✓[`follow`](https://github.com/boredowl-public/K4/wiki/Word---follow) | Follow a link between dictionary word headers
|✓[`ident`](https://github.com/boredowl-public/K4/wiki/Word---ident) | Print the identifier in a volatile dictionary word header
|✓[`execute`](https://github.com/boredowl-public/K4/wiki/Word---execute) | Execute the word addressed by the tos
|✓[`forget`](https://github.com/boredowl-public/K4/wiki/Word---forget) | Remove a word and all later volatile dictionary allocations
|✓[`allotable`](https://github.com/boredowl-public/K4/wiki/Word---allotable) | Push the available space in the dictionary \\(in bytes\\)     
|✓[`,`](https://github.com/boredowl-public/K4/wiki/Word---,) | Append one native value to the most recently created word
|✓[`allotn`](https://github.com/boredowl-public/K4/wiki/Word---allotn) | Allocate native integer cells after the most recently created word
|✓[`allotc`](https://github.com/boredowl-public/K4/wiki/Word---allotc) | Allocate aligned byte storage after the most recently created word
|✓[`create`](https://github.com/boredowl-public/K4/wiki/Word---create) | Create a word that pushes its parameter address

### Structs

See [Structs in K4](K4-Structs) for packed layouts, methods, non-payload fields and
parameters, and complete sender/receiver examples.

| Word | Purpose |
| --- | --- |
| [`struct`](Word---struct) | Define a packed binary type |
| `struct-from` | Recreate a packed type and instance from validated constructor metadata |
| `instance.receive` | Validate/copy a payload and record source/signum; no mailbox release or callback |
| [`signal-bind`](Word---signal-bind) | Register a static-schema receiving instance |
| [`signal-unbind`](Word---signal-unbind) | Disable a receiver registration |
| [`signal-run`](Word---signal-run) | EDDIE mailbox dispatch: copy, release, invoke `.received` |

### Classes

Refer to [Classes in K4](https://github.com/boredowl-public/K4/wiki/K4-Classes) for constructors, member types, methods, visibility, instances, bound references, and native-extension support.

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`class`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-class) | Mark a named colon definition as a class constructor
|✓[`field`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-field) | Declare a private, independently stored field for each class instance
|✓[`parameter`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-parameter) | Create an independently stored value with a public `.set` selector

### Control Structures

Refer to the [Control Structures](https://github.com/boredowl-public/K4/wiki/Control-Structures) discussion for comprehensive information.
  
| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`assert`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-assert) | Continue when the Boolean condition is true; terminate execution when it is false
|✓[`switch`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-switch) | Begin selector-based conditional execution
|✓[`case`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-case) | Begin a branch that runs when its value matches the current switch selector
|✓[`default`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-default) | Begin the final branch used when no case matches
|✓[`endcase`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-endcase) | Close a case or default branch
|✓[`endswitch`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-endswitch) | Close a switch structure and discard its selector
|✓[`return`](https://github.com/boredowl-public/K4/wiki/Word---return) | Exit the current compiled word, unwinding frames and loop state created by it
|✓[`leave`](https://github.com/boredowl-public/K4/wiki/Word---leave) | Terminate the nearest counted loop at its next loop boundary
|✓[`repeat`](https://github.com/boredowl-public/K4/wiki/Word---repeat) | Close a `begin ... while ... repeat` loop
|✓[`while`](https://github.com/boredowl-public/K4/wiki/Word---while) | Continue a `begin` loop while a flag is non-zero
|✓[`until`](https://github.com/boredowl-public/K4/wiki/Word---until) | Repeat a `begin` loop until a flag is non-zero
|✓[`begin`](https://github.com/boredowl-public/K4/wiki/Word---begin) | Mark the start of an indefinite loop
|✓[`abort`](https://github.com/boredowl-public/K4/wiki/Word---abort) | Stop execution and clear both stacks
|✓[`-J`](https://github.com/boredowl-public/K4/wiki/Word----J) | Push the outer loop's limit minus its index
|✓[`-I`](https://github.com/boredowl-public/K4/wiki/Word----I) | Push the nearest loop's limit minus its index
|✓[`J`](https://github.com/boredowl-public/K4/wiki/Word---J) | Push the next outer loop index
|✓[`I`](https://github.com/boredowl-public/K4/wiki/Word---I) | Push the nearest loop index
|✓[`loop+`](https://github.com/boredowl-public/K4/wiki/Word---loop+) | Advance a counted loop by a supplied increment
|✓[`loop`](https://github.com/boredowl-public/K4/wiki/Word---loop) | Advance a counted loop by one
|✓[`do`](https://github.com/boredowl-public/K4/wiki/Word---do) | Begin a counted loop from a start index to a limit
|✓[`else`](https://github.com/boredowl-public/K4/wiki/Word---else) | Begin the false branch of a conditional
|✓[`then`](https://github.com/boredowl-public/K4/wiki/Word---then) | Close a compiled conditional
|✓[`ifnz`](https://github.com/boredowl-public/K4/wiki/Word---ifnz) | Execute conditionally when tos is non-zero
|✓[`ifz`](https://github.com/boredowl-public/K4/wiki/Word---ifz) | Execute conditionally when tos is zero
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
|✓[`!16`](https://github.com/boredowl-public/K4/wiki/Word---!16) | Store the low 16 bits, little-endian
|✓[`@16`](https://github.com/boredowl-public/K4/wiki/Word---@16) | Fetch an unsigned 16-bit value, little-endian
|✓[`!`](https://github.com/boredowl-public/K4/wiki/Word---!) | Store a number at address             
|✓[`store`](https://github.com/boredowl-public/K4/wiki/Word---store) | Store a number at address         
|✓[`@`](https://github.com/boredowl-public/K4/wiki/Word---@) | Fetch a number from address             
|✓[`fetch`](https://github.com/boredowl-public/K4/wiki/Word---fetch) | Fetch a number from address         
|✓[`lookup`](https://github.com/boredowl-public/K4/wiki/Word---lookup) | Lookup a word given a string value        

### System

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`wordd`](https://github.com/boredowl-public/K4/wiki/Word---wordd) | Print the internal dictionary representation of a named word
|✓[`execd`](https://github.com/boredowl-public/K4/wiki/Word---execd) | Print execution diagnostics for a named word
|✓[`exit`](https://github.com/boredowl-public/K4/wiki/Word---exit) | End the calling task, or request platform-defined K4 termination/reset at the REPL
|✓[`state`](https://github.com/boredowl-public/K4/wiki/Word---state) | Push the current K4 compile and deferred-state flags
|✓[`$hist`](https://github.com/boredowl-public/K4/wiki/Word---$hist) | Print the command-line history
|✓[`$cmd`](https://github.com/boredowl-public/K4/wiki/Word---$cmd) | Copy a selected command-history entry into StringBuffer

### Stack Manipulation

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`stack`](https://github.com/boredowl-public/K4/wiki/Word---stack) | Print the stack        
|✓[`rstack`](https://github.com/boredowl-public/K4/wiki/Word---rstack) | Print the return stack
|✓[`clear`](https://github.com/boredowl-public/K4/wiki/Word---clear) | Clear the data stack
|✓[`quit`](https://github.com/boredowl-public/K4/wiki/Word---quit) | Stop execution and clear the return stack while preserving the data stack
|✓[`roll`](https://github.com/boredowl-public/K4/wiki/Word---roll) | Move the one-based nth stack value to tos
|✓[`pick`](https://github.com/boredowl-public/K4/wiki/Word---pick) | Copy the one-based nth stack value to tos
|✓[`rot`](https://github.com/boredowl-public/K4/wiki/Word---rot) | Rotate the top three stack values
|✓[`over`](https://github.com/boredowl-public/K4/wiki/Word---over) | Duplicate the second item on the stack to tos          
|✓[`drop`](https://github.com/boredowl-public/K4/wiki/Word---drop) | Pop tos and discard
|✓[`swap`](https://github.com/boredowl-public/K4/wiki/Word---swap) | Swap tos and tos-1          
|✓[`dup`](https://github.com/boredowl-public/K4/wiki/Word---dup) | Duplicate tos           
|✓[`r@`](https://github.com/boredowl-public/K4/wiki/Word---r@) | Copy the return-stack top to the data stack
|✓[`r<`](https://github.com/boredowl-public/K4/wiki/Word---r(less)) | Move the return-stack top to the data stack
|✓[`>r`](https://github.com/boredowl-public/K4/wiki/Word---(greater)r) | Move tos to the return stack

### Compiler

| Word | Function |
| -------------- | ---------------------------------------------------------- |
|✓[`:`](https://github.com/boredowl-public/K4/wiki/Word---(colon)) | Start compiling a word
|✓[`;`](https://github.com/boredowl-public/K4/wiki/Word---;) | End compilation          
|✓[`-:`](https://github.com/boredowl-public/K4/wiki/Word----(colon)) | Decompile a word          
