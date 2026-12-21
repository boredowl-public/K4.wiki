# Welcome to the K4 wiki!

[J4 structs: packed payloads, methods and automatic reception](J4-Structs).

This wiki provides an on-line reference for the K4 language. 

> **Learn and explore:** Read the [K4 Book](https://k4book.online/) for guided instruction, or visit the [KAT Wiki](https://github.com/boredowl-public/KAT/wiki) for the desktop application guide.

K4 is used as the operating system control language for EDDIE hardware that uses the K4/RT operating system. 

You would use the KAT application terminal to communicate with this hardware and execute K4 words remotely. KAT also allows you to embed the words that you develop in flash on the EDDIE device by editing and downloading blocks of code.

The J4 system is an offshoot of K4 that uses the same concepts, but it is tailored for automating the KAT terminal and building dashboards. Its technical reference can be found [here](https://github.com/boredowl-public/K4/wiki/J4-Language-Reference).

## Meet K4

K4 was born as a pure C++ implementation of a stack based language. We are developing K4 to run modest embedded hardware. We believe it provides us with:

A low-cost (to develop and to deploy) language.   

It requires little memory and is fast for what it does.  

It is very extensible by its dictionary based defining words (functions)

And we get the freedom to shape the language as we develop it.

K4 is like FORTH [(https://en.wikipedia.org/wiki/Forth_(programming_language)](https://en.wikipedia.org/wiki/Forth_(programming_language)). However our K4 is not an implementation of FORTH, nor of its cousin STOIC or for that matter any other particular stack based language. K4 is Bored Owl’s own language, which borrows heavily from this heritage, but is to suit the needs of our own systems for example Eddie.

Our K4 [blog](https://www.boredowl.com.au/k4-blog) will gradually take you through the process of developing the language especially in relation to Project Eddie.

## Language Topics

[Tasks: fork, coordination and worked example](https://github.com/boredowl-public/K4/wiki/K4-Tasks).

[Exceptions](https://github.com/boredowl-public/K4/wiki/K4-Exceptions).


[Stacks and Stack Notation](https://github.com/boredowl-public/K4/wiki/The-Stack-and-Stack-Notation).  
[Tokens, Numbers and Strings](https://github.com/boredowl-public/K4/wiki/Tokens).  
[String Handling](https://github.com/boredowl-public/K4/wiki/String-Handling).  
[Variables and Constants](https://github.com/boredowl-public/K4/wiki/Variables-and-Constants).   
[Code Frames](https://github.com/boredowl-public/K4/wiki/K4-Frames).

[Classes](https://github.com/boredowl-public/K4/wiki/K4-Classes).

[Binary data and bit fields](Binary-data-and-bit-fields) covers signed values, byte order and packed sensor data.

[I²C register access](I2C-register-access) covers register reads and writes on both controllers.

[Fixed-point arithmetic](Fixed-point-arithmetic) covers scaling, rounding, squaring and limiting sensor values.

[Compact K4 and packed memory](Compact-K4-and-packed-memory) covers [`@16`](Word---@16), [`!16`](Word---!16) and KAT optimiser settings.

[Structs: payloads, methods, local state and automatic reception](https://github.com/boredowl-public/K4/wiki/K4-Structs).

[Signals](https://github.com/boredowl-public/K4/wiki/Signals)

## Examples and Cheat Sheets

[KAT data recording cheat sheet](https://github.com/boredowl-public/K4/wiki/KAT-Data-Recording-Cheat-Sheet) — Create experiment runs, record J4 data, understand when recording stops, and export CSV files from KAT.
