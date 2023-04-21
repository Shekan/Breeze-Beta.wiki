Editing game memory is hacking 101, to hack the memory you must first find the memory address, here I will show you the some basic tools of Breeze to help you locate the easy to find memory addresses. First step is to decide on an item to search for. This item needs to be something that you can change in the course of playing the game and this item needs to [stay ](https://github.com/tomvita/Breeze-Beta/wiki/Basics-of-Search#mind-the-game-state)there while you do the search. 

One easy example is the Qty of an inventory item that you can consume. Say you have 10 apple, you launch Breeze and search for 10, you go back to the game and eat an apple, you come back to Breeze and search for 9, you go hack and eat another one, come back and search for 8, you do this change-search loop until you have just a small list of candidates then you hack it to see which one is the one that will give you lots of apple.

# Setup Profile to launch Breeze (optional)
In the course of the search you may need to launch Breeze frequently. Making it easier is the goal of this step. 
When you go home screen if you press up your cursor will be ready to launch profile when you press A

![2023042119372000-57B4628D2267231D57E0FC1078C0596D](https://user-images.githubusercontent.com/68505331/233627936-ec878748-9f73-4a76-a032-9f05aef448e9.jpg)

If you like you can take over profile and have Breeze instead when you press A

Goto "Settings" then press Y to toggle this option.

![2023042119473600-CCFA659F4857F96DDA29AFEDB2E166E6](https://user-images.githubusercontent.com/68505331/233628277-f84467e7-46d3-4df3-b78a-9216d560f020.jpg)
![2023042119474600-CCFA659F4857F96DDA29AFEDB2E166E6](https://user-images.githubusercontent.com/68505331/233628298-c992a98f-d54b-4d99-ad00-d9878074fe91.jpg)

After you did this, when you press A you will be launching the first app that hbmenu sees. Make it Breeze by "Staring" Breeze if it isn't the first one.
![2023042120020100-DB1426D1DFD034027CECDE9C2DD914B8](https://user-images.githubusercontent.com/68505331/233631198-795d580b-369a-47d6-be55-19db27781d98.jpg)

Now you can launch Breeze quickly by pressing "Home", "up", "A"
# Go to Search manager
![2023042119425200-CCFA659F4857F96DDA29AFEDB2E166E6](https://user-images.githubusercontent.com/68505331/233632092-97f1726e-d434-4537-85a6-984dbba48aae.jpg)

![2023042120424500-CCFA659F4857F96DDA29AFEDB2E166E6](https://user-images.githubusercontent.com/68505331/233640192-efd1ac56-f767-473a-af8a-e7afa4d00aae.jpg)

On the left panel you see the results of search. Place the cursor on the results that you want to use for continue search.
## The status line
You can see the number of candidates found by the search, "548,802" means this many candidates was found. This group of candidates is the result of a primary search for u32 ==* 85
## "Show candidates"
Let you see what was found by the search that produce this record. 
## "ExpandMenu"
To see all the buttons
## "VisibleOnly=1" 
Means only shortcut for buttons that are visible can be used, you may want to set it to 0 when you are familiar with the button short cuts.
## "Auto Start=1"
1 means you will not be ask for a name to record the search result. Number starting from 1 will be auto assigned for you.0 means you will be asked to name it.
## "AutoCotinue=1"
1 means you will not be ask for a name to record the secondary search ("Continue Search"). 0 means you will be asked to name it.
## "Search Setup"
Will take you to the menu to set up the search. You need to decide on the data type and what search mode you want to use
## "Edit A" "Edit B" "Inc A" "Dec A" "Inc B" "Dec B"
Let you set the value to be used for search condition
## "EQ cycle"
Is a quick way to setup the EQ search modes. "==" means equal to A. "==*" is a special search that uses the most commonly found datatypes (u32, f32, f64) and search all of them ( u32 == A, f32 == (float) A, f64 == (double) A
## "Range type"
Let you set up search range. "[A..B]" means anything that is between A and B. "[A,B]" means A followed by B, "[A,,B]" means A and B within the distance specified by "A,,B distance = ?" in the screen shot above that is 10. Once the search found A it then look for B within this distance from where A was found.
## "Start Search"
Starts a primary search. Means searching all RW memory that matches the search condition.
## "Continue Search" 
Starts a secondary search. Search through the list of previously found candidates(in the record you placed the cursor on) for those that match the search condition. 
## "Memory dump"
Take a snap short of the whole memory content. This can be used by a secondary search that requires a previous value
## "SAME cycle" "DIFF cycle" "MORE cycle" "LESS cycle"
Quickly setup the exact value unknown search. For example you make a memory dump, play the game expect the value to have changed, you don't know what it might be but if you want to guess that the value has increased then you perform a ++ search (MORE), If you don't even want to guess that it has increased then you do a DIFF. If you are certain that the value didn't change then you do a SAME(don't do this on a memory dump as the result might be so many that it blows the file size limit for FAT32)












