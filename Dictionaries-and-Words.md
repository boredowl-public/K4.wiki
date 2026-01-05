# Words

Words are a specific data structure in memory with the form:

<img width="574" height="256" alt="rect1" src="https://github.com/user-attachments/assets/8089b3fe-9215-41b3-a25c-e126adc8cf96" />
### The IDENTIFIER

The identifier has a one byte header and 14 trailing bytes. The header byte has a 'precedence' bit in the MSB. This tells the system that when this word is encountered it is executed straight away and not compiled. The remaining seven bits provide the length of the identifier from 1 to 14 characters.

Identifiers created with larger than this limit are truncated, and trailing characters are not matched. All words use the identifier so they can be found so the first 14 characters must be unique.

Fourteen is significant in that 14 + 1 header byte + 1 flag byte = 16 bytes which aligns well in 32 and 64 bit archtectures without wasting space. Our default value is 14, but some systems could be compiled with 6 to save memory or 30 if you really like long word identifiers!

### Flags

The flags byte allows us to add attributes to our word that restrict or modify our interaction with it. Some flags tell us a word is a string and others that the word is a float or the root of another vocabulary.

### Previous Pointer

The system stores a reference to the most recently defined word. When searching for a word, we start at this reference, and each time we don't match, we move down the dictionary using this pointer until we find the word. At the bottom of the dictionary, this pointer is NULL so we know to stop searching.

### Execution Pointer

K4 has four ways to execute a word:
* Directly. In this case the pointer points to a binary function that executes some machine code for us.
* As a numeric literal. In this case the execution pointer points to code that loads the data in the param field onto the stack.
* As a string literal.

### In C/C++

`#define MAXILEN 	14				// bytes for storing identifier (only this many chars in ident significant)`   

`/*`   
` * Identifier structure, one byte length, MAXILEN bytes characters`   
` */`   
`typedef struct Identifier {`   
`	uint8_t ilen;`   
`	char ident[MAXILEN];`   
`} IDENT;`   
  
`/*`   
` * Standard word structure`   
` */`   
`typedef struct Word {`    
`       IDENT ident;                             // identifier`   
`       uint8_t flags;                           // signalling type etc`   
`       struct Word *prev;                       // link field`   
`       union {`   
`              int (*exec)(IDENT *x);            // code field`   
`              struct Word *vroot;               // effective dictionary root when this is a vocab word`   
`                                                // Dict.dictroot is set to this field when this vocab`
`                                                // is selected`   
`       };`    
`       union {`   
`              impl_t param;                     // at least one param`   
`              struct Word *vlistptr;            // or a vocab link (between vocab words) to create`   
`                                                // the vocab linked list`   
`       };`   
`} WORD;`   