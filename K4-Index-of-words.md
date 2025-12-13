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
presume     | Resumes writing of persistent values 
ppause      | Stops writiing persistent values to hardware
pload       | Loads all persistent values for a given dictionary   
| [psave](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-psave)       | Save a variable to persistent storage

### Floating Point

| Word | Function |
| -------------- | ---------------------------------------------------------- |
f>           | floating point greater than  
f<           | floating point less than  
feq          | floating point equality  
fe
fln            
fpow
ftan           
fcos
fsin           
fpi
f/             
f*             
f-             
f+
ftoi           
itof
stof           
.f
floats?

### Strings

| Word | Function |
| -------------- | ---------------------------------------------------------- |
sreplace       
strip
stoi           
substr
strloc         
strcpy
strapp         
strcmpx
strcmp         
strlen

### Frames

| Word | Function |
| -------------- | ---------------------------------------------------------- |
->}            
{?
#st            
#ld
()             
}
{

### Blocks

| Word | Function |
| -------------- | ---------------------------------------------------------- |
blkwr          
blkrd          
blk&           
blkcl          
blkcr          
blkop  

### Interrupts
        
| Word | Function |
| -------------- | ---------------------------------------------------------- |
&              
interrupt      
ienable        
vector         
nop

### Variables

| Word | Function |
| -------------- | ---------------------------------------------------------- |
?flags         
flags          

### Files

| Word | Function |
| -------------- | ---------------------------------------------------------- |
closew         
closer         
write          
readn          
readd          
openw          
openr          
file?          
filesys?

### Utility

| Word | Function |
| -------------- | ---------------------------------------------------------- |
random

### Time Keeping

| Word | Function |
| -------------- | ---------------------------------------------------------- |
daysec         
epoch

### Unclassified (Yet)

| Word | Function |
| -------------- | ---------------------------------------------------------- |
red            |
slen           |
#>             |
$hist          |
$cmd           |
$@             |
$!             |
$>             |
MAXSTR         | A constant that constrains the maximum system string size (StringBuffer, OutputBuffer) 
!->            |
->             
]c             
]              
\<\<n            
\>\>n            
\<\<             
\>\>             
1-             
1+             
forget         
'              
longdump       | Displays memory area as longs integers in hexadecimal
hexdump        | Displays memory are as bytes in hexadecimal
type           
allotable      | Displays the available space remaining in dictionary
,              
allotn         
allotc         
create         
quit           

### Control Structures
  
| Word | Function |
| -------------- | ---------------------------------------------------------- |
leave          
repeat         
while          
until          
begin          
abort          
-J             
-I             
J              
I              
loop+          
loop           
do             
else           
then           
ifnz           
ifz            
if             
zero           
~              
not            
xor            
or             
and            
\=              
\>              
\<              
!c             
@c             
!              
store          
@              
fetch          
lookup         
$variable      
variable       
constant       
wordd          
execd          
exit           
execute        
ident          
follow         
addr           
0-         | push the arithmetic negative of the tos    

### Stack manipulation

| Word | Function |
| -------------- | ---------------------------------------------------------- |
stack         | Prints the stack 
rstack        | Prints the return stack 
clear         | Clears the main stack 
roll           
pick           
over           
rot            
over           
drop           
swap           
dup            
r@             
r\<             
\>r             
\.?             
\.\.d            
\.\.x            
\.\.             
\.d      | Print top of stack as decimal number       
\.x      | Print top of stack as hexadecimal number       
\.       | Print top of stack       
/%       | Integer divide and remainder      
%        | Integer modulus top of stack      
/        | divides top of stack      
\*       | multiplies top of stack       
\-       | subtracts top of stack       
\+       | adds top of stack       
"?       |      
."       | switch to string input tokenising      
\;       | finish compiling a word       
-:       | decompile a word (beta)      
:        | begin compiling a word      
zz       | push 0 to stack      
state    | print system state (compiling/interpreting/deferred)      

### Vocabularies

| Word | Function |
| -------------- | ---------------------------------------------------------- |
| ?vocab         |
| vocabs         | Displays all the vocabularies and the number of words in each
| !vocab         |
| setvocab       |
| $vocab         |
| vocab          |
| include        | Reads a file and executes it
| execbuffer     | Execute the string in the StringBuffer as a K4 statement

