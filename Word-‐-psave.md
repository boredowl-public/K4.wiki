\<var\> \<n\> psave
# psave

Save specific variable given by word address \<var\>. The size parameter \<n\> saves n number sized values after the variable for saving arrays.   The dictionary used for the save is the current dictionary.

### Stack Notation

`<var> <n> ->`

### Example:

`variable x allotn 4`  
`addr x 4 psave`     

The first line creates an array of four numbers. The second line uses `addr x` to get the address of x then 4 numbers are saved using psave.