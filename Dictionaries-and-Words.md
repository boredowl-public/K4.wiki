# Words

Words are a specific data structure in memory with the form:

`+---+------------------------+---+`    
`| N | (Identifier - N bytes) | F |`    
`+---+------------------------+---+`    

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