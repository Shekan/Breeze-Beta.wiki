# Here is a walk through of making a simple ASM cheat using Breeze
### In this example we shall make a code to hack the coin count
We be making a cheat for "Double Dragon Gaiden : Rise of the Dragons 1.0.1 TID: 010010401BC1A000 BID: 5D072C126CE0DBA1"
![2023112522094300-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/14b70495-163b-494c-af52-c7d4e83f50f9)

![2023080109553800-A06A6DBA92551E79597A07751318AE20](https://github.com/tomvita/Breeze-Beta/assets/68505331/c37ab326-02bc-4bbf-9837-79bb81af6c34)
### Start searching for the value we see on screen
![2023080109564300-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/4c59ebc8-d98e-4a38-b0ce-7cad2478fe71)
We found 124 candidates
### Play the game then search again
![2023080109572000-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/c4b844e1-ade5-4d80-9285-40208cb045f7)
We have narrowed it down to one candidate
### Hack the memory to see if that is the correct one
![2023080109584200-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/c1a0d92f-53d2-4dc6-bc8e-69a48ca925be)
Edit the memory and go back to the game to check
![2023080109585600-A06A6DBA92551E79597A07751318AE20](https://github.com/tomvita/Breeze-Beta/assets/68505331/894c4bfe-40e9-4063-b3ec-1cb03447a6b1)
Some game don't refresh the number on screen until the game changes the value, in this example you have to get some coin to see if the hack works
### Go to memory explorer and set a break point on this memory
![2023080109593000-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/16dbce4c-1547-4f14-bbc2-12e95ca6adc6)
Activate these buttons "SetBreakPoint", "Gen2Attach", "Execute Watch"
### Play the game a bit for the game code to have a chance to access the memory
![2023080110002400-A06A6DBA92551E79597A07751318AE20](https://github.com/tomvita/Breeze-Beta/assets/68505331/c5524ca8-1bd4-40ff-9a5c-50edbb6d018b)
### Check the result in Gen2 Menu
![2023080110005300-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/045d5788-8f77-4ba0-b143-492453ba2084)
When you are satisfied that you have given the game code enough time to be captured stop the watch with "Gen2Detach"
![2023080110014800-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/116576c7-65cc-45d4-aaf9-d2a8ea7eb0cc)
There are two instruction captured, ldr is a read instruction and str is a write instruction. 
### Check if the code only access the target we want to hack
Place a watch on the instruction "Select", "Watch instruction", "Gen2Attach", "Execute Watch". Go play the game a bit.
![2023080110023800-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/c5413337-e166-4a19-bde4-697fcb255405)
We are lucky and on first try we found a code that access only one memory address
"Gen2Detach" and it is the address that we want to hack
![2023080110025000-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/794602f6-6bb7-4ccb-81bb-4acf5784c24a)
### look at the disassembly of the code target found
"Select" the address field of the watch and it will bring you there
![2023080110034200-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/1b98e92d-b10c-4840-9261-4a10f797ba38)
The add instruction looks interesting
### Add the found code to cheat
![2023080110053100-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/524d6e4b-45dd-4589-ac83-0db1c75ec938)
### Modify the added code to get the result that we want
![2023080110065700-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/913bc11d-9f50-4224-8303-9613519882e9)
"copy", "paste below", select the second line and edit it with "ASM/keycombo edit"
![2023080110080400-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/a510eb41-5546-47ed-be97-08adc8fba0d9)
We speculate that w1 has the delta and a lsl#4 is making it 2^4 time bigger. 
### Test the code
Test the code by playing the game to verify that it is indeed changing the behavior of the game correctly. 
### Other variation of code to hack the coins
We can also hack the quantity directly, refer to the disassembly above, the game code read the value, add to it then write it back, we can do a hack of the read instruction to put any value that we want the coin to be
![2023080111144900-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/2cdd5b87-0aad-4a40-9283-02aed3ecaccf)
A limitation of in place hack is a single ARM64 instruction is fairly limited in what it can do, for example here the biggest number we can have is 0xFFFF. If we want a bigger number we need to have a code cave to have more instructions to make what we want happen
### Making a cheat with code cave
![2023080111231100-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/f7961735-c3b8-4592-ba6b-761e84ec478b)
![2023080111425800-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/665ccc4d-9a5a-4864-9292-5d1336010555)
You can edit with just Breeze or you can edit with some other text editor. The file name is the label for the cheat (the file name is shown on the screen)
* ldr w8, a //This line load register w8 from the label a
* return: b code1+4 //This line returns from the code cave
* a:.word 10000 //This is where you put the value you want to load
![2023080111440500-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/8e1fd1c8-4972-4760-b460-170c82488fe7)
Use the "Add ASM" button to assemble the code. 
### Making off code
All ASM cheats requires a off code to turn off. I kept the off code in the first line of the cheat which subsequently get override by the next code. This button can be used to make the off cheat with that.
![2023080108432500-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/4e2c373f-b78a-4af1-a4fb-1afab5f45b21)


