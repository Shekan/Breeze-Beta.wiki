### Install my fork of dmnt gen2
![2023080114312600-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/328ebef6-34f8-4d93-a13b-ed8a91bf6b23)
### Enable gen2 fork in your system_settings.ini
you need these lines in the file /atmosphere/config/system_settings.ini 
* [atmosphere]
* enable_standalone_gdbstub = u8!0x1
* enable_htc = u8!0x0
### Enable dmnt gen1 to be loaded when gen2 is enabled
you need this directory to be present \atmosphere\contents\010000000000000d, from beta80 onward it won't be created for you, you will have to create it manually
### If you have no clue how to edit files on Switch
You can have my system_settings.ini. Bear in mind that then any customization done to that file by some others for you will be lost 
![2023080114345500-CCFA659F4857F96DDA29AFEDB2E166E6](https://github.com/tomvita/Breeze-Beta/assets/68505331/d748ff32-1a6d-4b9e-a648-8074e2eb0ffe)

### Reboot Switch for change to take effect