After you found a memory location you want to hack the next step is to hook a code that will lead you that change

## Watch the memory location with Gen2 menu and get a list of candidates
In memory explorer point the cursor at the memory you want to hack press "SetBreakPoint" which will bring you to Gen2 menu. "Gen2Attach" followed by "Execute Watch" will start the watch. Go back to the game and play it a bit. Then come back to see if some candidates had been captured. If the list is empty it means you did not play the game until that memory had been access. (by default both Read and Write will be captured, you can customize that with the "Read=" and "Write=" buttons before you execute watch)  
If you are satisfied with the amount captured then "Gen2Detach"

## Check what the candidates do
The next step is to put a watch on the instructions to see what memory the code access
