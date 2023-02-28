# Setting menu
![2023022810294300-CCFA659F4857F96DDA29AFEDB2E166E6](https://user-images.githubusercontent.com/68505331/221738544-3ef95f03-9f57-49b7-b355-1753a40e7d1b.jpg)

## Sysmodule manager
![2023022810353900-CCFA659F4857F96DDA29AFEDB2E166E6](https://user-images.githubusercontent.com/68505331/221738864-d49e0cd9-9ba3-46ca-8c7b-87dd24707603.jpg)
Optional sysmodules can be enable here.
### Tesla
Tesla is a sysmodule required to enable overlay. Tesla consume a large amount of memory and is known to have problem with EdiZon and some games (for example MHR). I would recommend turning it off at the first sign of trouble. Tesla is not part of Breeze.
### 010000000000d609
You will see this if gen2 fork is installed. You can't disable it here. Delete the directory /atmosphere/contents/010000000000d609 to use the original
### sys-ftpd-10k
This is a ftp sysmodule. My fork enlarge the buffer to slightly increase the transfer speed. This is bundled with Breeze but turn off by default. I have it on all the time so I can easily transfer cheat code into the Switch
### NoExes
My fork is bundled with Breeze but turn off by default. This is required to enable pointer searcher se to communicate with Switch. This is backward compatible with JNoexs. If you have the original you need to remove it for this to work as it listen to the same port (for backward compatibility).
## Profile shortcut
Enable this will make profile short cut launch Breeze. Toggle it off the make it launch profile again. You can also launch profile when this is on by holding R
## Combo keys =
This is the number of keys you can have when you customize a cheat with activation key press. If you want to have a cheat that activate by pressing say ZL+ZR+L+R then you need the number to be 4. Default is 2. You don't have to reduce this to use a smaller number of keys as you can repeat the same keys. Breeze only record unique key press
## Use titleid =
Default 1. Set this to 0 to use title name, there are some games that has title name that isn't compatible with PC file system and cannot be seen by ftp. I prefer title name as they are easily recognized compared with titleid
## Use starfield as background =
Set this to 0 to see the screen of the game
## Install gen2 fork
Only support 1.4 and above. You need gen2 fork to use any gen2 features of Breeze.

As per official atmosphere, you also need these two lines in atmosphere/config/system_settings.ini to enable gen2

[atmosphere]

enable_standalone_gdbstub = u8!0x1

## Use Dpad for Left panel item select =
0 use left stick
## Search Code Segment =
1 to search for code
## Search Main only =
This will limit search to main so if you already know what you want to find is in main this will make the search faster
## Install dmnt fork
My fork make some code type extension. https://github.com/tomvita/Breeze-Beta/blob/master/cheats.md
## VisibleOnly
1 is default. Only buttons that are visible can be activated with the corresponding short cut. 0 will allow short cut keys to be used when the button is not visible. This setting is found in Search Manager but it is global and affects all menu 
![2023022811230400-CCFA659F4857F96DDA29AFEDB2E166E6](https://user-images.githubusercontent.com/68505331/221745391-071ce427-3e8d-4098-9cb3-450a03199436.jpg)






  