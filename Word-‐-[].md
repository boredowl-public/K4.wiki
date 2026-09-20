# []

> **Update — 20 September 2026:** The cell-indexing word `]` has been renamed to `[]`. Its stack effect and indexing behaviour are unchanged. Update existing K4 source to use `[]`; the old spelling is no longer registered.

Pop a number of numbers from the stack and then a memory address. Calculates the memory address that many numbers ahead of the given address and pushes it.

Allows for array indexing.

### Stack Notation

`<address> <n> [] -> <address+n(numbers)>`   

### Example:

`>variable a 4 allotn`   
`>a 3 [] fetch .`   
`0>`   
`>1234 a 3 [] store`   
`>a 3 [] fetch .`   
`1234>a 0 [] fetch .`   
`0>`      

The example declares a variable `a` with five numbers in total (original parameter plus four allotted). The second line calculates the address of the element at index 3 (the fourth element) and fetches it. As expected it prints `0`. Then we push 1234 onto the stack, calculate the address of the element at index 3 (the fourth element) and saves it there. Then we fetch that element at index 3 (the fourth element) and it prints `1234` as desired. Likewise fetching the zero-eth element prints its uninitialized value `0`.

### See also:

[`[c]`](https://github.com/boredowl-public/K4/wiki/Word-%E2%80%90-%5Bc%5D)   
[`allotc`](https://github.com/boredowl-public/K4/wiki/Word---allotc)   
[`fetch`](https://github.com/boredowl-public/K4/wiki/Word---fetch)   
