```css
<style>
  /* Basic table styling */
  table {
    width: 80%; /* Control the width */
    border-collapse: collapse; /* Collapse borders for a cleaner look */
    margin: left; 
  }
  /* Style table headers and cells */
  th, td {
    width: 400px;
    border: 1px solid #999; /* Add borders */
    padding: 0.5em; /* Add some spacing */
    text-align: left; /* Align text */
  }
</style>
```
Welcome to the K4 wiki!

This wiki provides an on-line reference for the K4 language and operating system

## Index of words:

### Basic

| Word | Function |
| ---- | -------- |
[false](https://github.com/boredowl-public/K4/wiki/Word:-false) | push false to stack  
[true](https://github.com/boredowl-public/K4/wiki/Word:-true) | push true to stack  
\*)             
(\*

### Execution and debug

| Word | Function |
| ---- | -------- |
| [words](https://github.com/boredowl-public/K4/wiki/Word:-words)        | list all the words in the current vocabulary  
             
### Console I/O

| Word | Function |
| ---- | -------- |
| input | Wait for a line of input from user  
| spaces | print n spaces on console   
| space | print one space on console   
| flush | flush output to console  
| emit | emit a single character  

### Persistent Variables

presume        
ppause         
pload        -   
psave        - Save a variable to persistent storage

### Floating Point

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

->}            
{?
#st            
#ld
()             
}
{

### Blocks

blkwr          
blkrd          
blk&           
blkcl          
blkcr          
blkop  

### Interrupts
        
&              
interrupt      
ienable        
vector         
nop

### Variables

?flags         
flags          

### Files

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

random

### Time Keeping

daysec         
epoch

### Unclassified (Yet)

red            
slen           
#>             
$hist          
$cmd           
$@             
$!             
$>             
MAXSTR         
!->            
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
longdump       
hexdump        
type           
allotable      
,              
allotn         
allotc         
create         
quit           

### Control Structures
  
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
0-         - push the arithmetic negative of the tos    

### Stack manipulation

stack          
rstack         
clear          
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
\.d             
\.x             
\.              
/%             
%              
/              
\*              
\-              
+              
"?             
."       - switch to string input tokenising      
\;       - finish compiling a word       
-:       - decompile a word (beta)      
:        - begin compiling a word      
zz       - push 0 to stack      
state    - print system state (compiling/interpreting/deferred)      

### Vocabularies

?vocab         
vocabs         
!vocab         
setvocab       
$vocab         
vocab          
include        
execbuffer     

