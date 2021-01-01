To work with the project, checkout the git repo:
  - `git clone <url of this repo> <NaoTH-Projekt/Naoth-2020>`

where `<NaoTH-Projekt/Naoth-2020>` is the desired path to the repository on your machine.

## Dependencies ##
1. Visual Studio

   - Install Microsoft Visual Studio 2013 Community Edition from    
     http://go.microsoft.com/?linkid=9863609
   - **Note:** The project is optimized for VS2013 it is therefore recommended to use it.
   - **Note:** it's possible to update the Solution to newer version with ``<PATH_TO/devenv.exe> SolutionFile | ProjectFile /upgrade`` but our project is not guaranteed to work with newer Visual Studio Versions.
   - **Configure:** After a fresh installation you should adjust following configurations
      - change tab size and indent size to 2 and enable "Insert Spaces" here  ``Tools->Options->Text Editor->C++->Tabs``
      - enable the "Build"-toolbar (right klick on the top toolbar) 

2. Cygwin:
   - If you like to use a linux like ssh+sftp connection, you need to install Cygwin
   - Get [cygwin](http://www.cygwin.com)
   - Install cygwin, for example to `C:\cygwin`
     - **Required**: Select the package *make* for installation
     - **Required**: Install the package *openssh: The Open SSH server and client programs*
     - **Required**: Install the *mintty: Terminal emulator with native Windows look and feel* shell package.
     - **Optional**: To add mintty to the windows context menu you have to install the cygwin chere package and execute `chere -i -t mintty` in  a cygwin console  

3. NetBeans:
   - NetBeans is needed for other tools of the NaoTH Project
   - Get [NetBeans](https://netbeans.org/downloads/index.html)
   - Install NetBeans
      - **Important**: Make sure that your Java Path is properly set before installing, otherwise it won't work!

## Toolchain ##
- **Note:** for team internal development clone the toolchain repo!
- clone the [toolchain repo](https://scm.cms.hu-berlin.de/berlinunited/tools/windowstoolchain) or download it from the [release page](https://github.com/BerlinUnited/NaoTH/releases) and unpack it to `<NaoTH-Projekt/NaoTHToolchain>`
- set up the paths
  - **easy:** run the `setup.bat` as Administrator
- (optional) Manual Path configuration  
  There are two possibilities to configure the needed paths: environment variables or config file. To set up the manual path configuration with a config file follow these steps:
  - use the template file from  `<NaoTH-Projekt/NaoTHToolchain>/projectconfig.user.lua`
  - copy it to the `<NaoTH-Projekt/Naoth-2020>/NaoTHSoccer/Make`
  - if a path is set to `nil` in `projectconfig.user.lua` it will be ignored, so, you have to set only those which you really need

## Compile the NaoTH-Project ##
> TODO: explain more about compiling with visual studio, and explain that premake5 --protoc is not necessary
 
- Go to the `<NaoTH-Projekt/Naoth-2020>/NaoTHSoccer/Make` directory and execute the following commands:
  - run `generateAll-vs2013.bat` to create Visual Studio 2013 project files
  - `premake5 --protoc` to create protobuf files
  - with cygwin run `./compileGame.sh` to compile the naoth project for the robot

## Additional tools for development ##
We use different tools with our project:
1. **XabslEditor**
  - For editing and compiling the robots behavior
  - clone: `git clone https://github.com/BerlinUnited/xabsleditor.git`
  - load the Netbeans project from `xabsleditor` and run the application
  - manual (after the project was loaded once with netbeans):
    - change dir `cd xabsleditor`
    - compile: `./gradlew.bat clean build`
    - run: `./gradlew.bat run` or `./dist/xabsleditor.bat` or `java -jar dist/lib/xabsleditor-1.2.jar`
2. **RobotControl**
  - For controlling, modify and analyze the nao robot
  - load the Netbeans project `RobotControl` and run the application
    - File->Import Project `<ProjectDir>`/RobotControl
  - manual:
    - compile: `./gradlew.bat clean build`
    - run: `./gradlew.bat run` or `./dist/robotcontrol.bat` or `java -jar dist/lib/RobotControl.jar`
3. **NaoSCP**
  - For deploying and setup of the nao robot
  - load the Netbeans project from `NaoSCP` and run the application
    - File->Import Project `<ProjectDir>`/NaoSCP
  - manual:
    - compile: `./gradlew.bat clean build`
    - run: `./gradlew.bat run` or `./dist/naoscp.bat` or `java -jar dist/lib/NaoSCP-1.1.jar`
4. **Simspark**
  - to run a simulated version of our naoth project
  - check the [Simspark Setup Guide ](Simspark-Windows-Setup) for installation instructions
5. **Python**  
For working with logfiles we have a set of python scripts in the `utils/py` folder. The basic functionality is inside a the naoth python package which you can install with pip:
   - run `pip install -e naoth` in the `<repository>/Utils/py` this will install protobuf as well 

### Setup for NaoSMAL ###
If you want compile the NaoSMAL lib, you need the naoqi toolchain (https://community.aldebaran.com/en/resources/software). 
`Download the C++ SDK 2.1.4 Linux32` and extract the files and put them somewhere "appropriate", e.g. to the `NaoTHToolChain/toolchain_nao` directory. Now you can add the path in your `projectconfig.user.lua` to the variable `AL_DIR`. For example:
```
AL_DIR = NAO_CTC .. "/naoqi-sdk-2.1.4.13-linux32/"
```

## Known Issues ##
**Premake5 is not found**  
  - can happen if your PATH is exceeding the 1024 character limit if PATH is set with setup.bat
  - Solution add it manualy to the Path. Note that trying to append to PATH with the setup.bat script can delete the last characters until the string that should be appended fits. In this case other paths are corrupted and don't work anymore.

**RobotControlGUI, NaoSCP and the xabsl editor don't scale correctly for high resolution displays**  
  - to fix this install java jdk 11+

**Java 11:**  
Java FX is not part of Java 11. It must be installed separately.
