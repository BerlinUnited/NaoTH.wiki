## Generate Project Files ##
Open command line in the directory `NaoTHSoccer/Make` and run  
 - VisualStudio 2013: `premake5 vs2013`  
 - QTCreator: `premake5 qtc27`  
 - Make: `premake5 gmake`  
 - Nao: `premake5 --platform=Nao gmake`
 - Nao(linux alternative): `./compileGame.sh`

**Note:** Alternatively you might use one of the prepared *.sh or *.bat scripts.

## Options ##
 - `--protoc`: force the generation of the new protobuf message files
 - `--Wno-conversion`: disable the type conversion check
 - `--Wno-misleading-indentation`: disable "misleading indentation" checks for gcc (6.0+)
 - `--Wno-ignored-attributes`: disable "ignored attributes" checks for gcc (6.0+)

Example: `premake5 --protoc --Wno-conversion gmake`

## Build##
After you've generated the project files, a new directory `NaoTHSoccer/build` has been created.
This directory contains all the generated project files as well as the intermediate build results.
The final results of a compilation, i.e., executables or libs, will end up in the directory `NaoTHSoccer/dist` which will be automatically created.

### Build for your local machine ###
Depending on the IDE you use, open the directory and load the project files `NaoTH.sln` for Visual Studio or all of the `*.creator` files for the QTCreator.

### Build for Nao ###
In the directory `NaoTHSoccer/build` run the command
```
make config=optdebugnao
```
This will build both binaries which you need to run the code on the Nao: **NaoRobot** and **NaoSMAL**.
To build only one of them, e.g., NaoRobot, use
```
make config=optdebugnao NaoRobot
```
The configuration `optdebugnao` produces `-O2` optimized binaries. In case you want to debug you binary with gdb and need the debug symbols use the option `debugnao`.

#### NaoSMAL ####
To compile NaoSMAL the naoqi toolchain is needed (see [NaoTH Setup](NaoTH-Setup)).
In the `NaoTHSoccer/build` directory run the command
```
make config=optdebugnao NaoSMAL
```
