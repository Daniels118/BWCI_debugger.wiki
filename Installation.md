# Installation
Follow these steps:
1. install the _Black & White Scripting Tools_
2. install the _BWCI Fan Patch_
3. install the [Mods loader](https://github.com/Daniels118/BW_mods_loader)
4. download the latest `debugger.dll` from the [release page](https://github.com/Daniels118/BWCI_debugger/releases) and put it in the `mods` folder
5. in the folder `Scripts\CreatureIsles` create a subfolder named `sources` and place here the source CHL files
6. run _Setup.exe_, check _Windowed mode_ and save
7. in the game folder create a batch script named _gdb.cmd_ with the following content:
```batch
@echo off
set PATH=%~dp0Scripts\CreatureIsles\sources;%PATH%
cd /d "%~dp0"
start CreatureIsle.exe /console /consolepos bl /windowpos br /gdb /gdb:script init.gdb /debug:src "%~dp0Scripts\CreatureIsles\sources"
```
Here an explanation of the flags:  
`/console` opens a console window  
`/consolepos bl` sets the console window position in the bottom left corner of the screen  
`/windowpos br` sets the game window position to bottom right corner of the screen  
`/gdb` select gdb as debug interface  
`/gdb:script init.gdb` searches for a file named init.gdb in the source folder and executes it at startup  
`/debug:src ...` sets the CHL source folder
