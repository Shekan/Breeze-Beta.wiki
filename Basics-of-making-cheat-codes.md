Code works by modifying memory. Hacking the right memory address with the right value gives the desired change in game behavior
# ASLR
Address space layout randomization is performed every time a game starts. This means the game addresses are never the same when you restart a game. 
# Re acquiring the addresses found previously by memory search
The game memory address that is found in search needs to be re acquired. Luckily the second time around it is easier. Here are some of the method to require those memory address
## Main base address + offset
## Pointer chain
## Register content of game code

