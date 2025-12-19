# stoi

<s> stoi : attempts to parse <s> as a number (including hex‘0x’ prefixed number). If it is successful the tos will be true and the next element will be the number value. If it cannot parse a number the top of stack is false. Can be used with an if statement:
			>: testint stoi if .x else \! emit then ;
			>.” 0x123” testint
			0x123>
			>.” Ants” testint
			!>


### Stack Notation

`%stack%`

### Example:

`example`   


...

### See also: