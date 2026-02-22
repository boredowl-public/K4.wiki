# listint

listint - Lists all the interrupt vectors that are assigned to words and their enable/disable status.

### Stack Notation

`n/a`

### Example:

`>: tick \. emit ;`   
`>0 vector tick`   
`>listint`   
`00	           tick	(disabled)`   
`>true 0 ienable`   
`>listint`   
`00	           tick	(enabled)`   
`>false 0 ienable`      
`> `     
  

In the example, a simple word that prints `.` is created. It is attached to vector 0 which is the system tick vector. Then we enable interrupts for vector 0 and the system starts print `.` until we disable the interrupt.

At each stage we use `listint` to show the interrupt table. For the sake of clarity, the effect of the `tick` interrupt on the console is edited out.

### See also:

[`vector`](https://github.com/boredowl-public/K4/wiki/Word---vector).   
[`ienable`](https://github.com/boredowl-public/K4/wiki/Word---ienable).   