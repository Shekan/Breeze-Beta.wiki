Code works by modifying memory. Hacking the right memory address with the right value gives the desired change in game behavior
# ASLR
Address space layout randomization is performed every time a game starts. This means the game addresses are never the same when you restart a game. 
# Re acquiring the addresses found previously by memory search
The game memory address that is found in search needs to be re acquired. Luckily the second time around it is easier. Here are some of the method to require those memory address
## Base address + offset
Some memory addresses has a constant offset from main base address or heap base address. 
## Pointer chain
Pointers that originated from main data segment sometimes lead to a chain of pointers that eventually lead the the desired memory addresses. What is needed is a series of offsets. To find these offsets is call pointer search.
## Register content of game code
Game code is given the memory addresses of interest. By hooking game code and using the register content when the code execute we can have access to the memory address that we wish to acquire. 

