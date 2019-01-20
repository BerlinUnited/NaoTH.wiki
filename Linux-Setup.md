## Dependencies ##
1. Install the following software with your package manager of your distribution

  - Java (JDK) 8 `openjdk-8-jre`
    - _OpenJDK 9 doesn't work with Netbeans yet (Dec. 17)_
  - JavaFX `openjfx`
    - _if openjdk is installed, JavaFX ships with Oracle Java_
    - for the VideoAnalyzer-Dialog in RobotControl it is evtl. necessary to install `ffmpeg-compat-55` package (Arch)
        - https://wiki.archlinux.org/index.php/java#JavaFX.27s_MediaPlayer_constructor_throws_an_exception
  - gcc, g++ and make: `build-essential`
  - cmake: `cmake`
  - zlib: `zlib1g-dev`
  - Git: `git`
  - QtCreator: `qtcreator, qt4-qmake libqt4-dev`
  - Netbeans: `netbeans`
  - for lua: `libreadline-dev`

  ```sudo apt-get install openjdk-8-jre openjfx build-essential cmake zlib1g-dev qtcreator git netbeans qt4-qmake libqt4-dev libreadline-dev```

2. additional, but not required:
  - Configure cmake build scripts: `cmake-curses-gui`

## Toolchain ##
1. check out the latest Toolchain from the LinuxToolchain repository
  - `git clone --depth 1 https://gitlab.informatik.hu-berlin.de/berlinunited/tools/LinuxToolchain.git`

OR

  - download the latest LinuxToolchain from [https://gitlab.informatik.hu-berlin.de/berlinunited/tools/LinuxToolchain/-/archive/master/LinuxToolchain-master.zip)
2. after cloning / extracting:
  - run the `setup.sh`
(Note: If you want to use the default path configuration in ~/.profile you have to restart your computer because this file is only read by the login shell and/or your session/window manager during start up)

### (optional) Manual Path configuration ###
  There are two possibilities to configure the needed paths: environment variables or config file. To set up the manual path configuration with a config file follow these steps:
  - copy the generated file `projectconfig.user.lua` from the toolchain directory
  - and copy it to the `<repository>/NaoTHSoccer/Make`
  - if a path is set to `nil` in `projectconfig.user.lua` it will be ignored, so, you have to set only those which you really need
  - if you want to use your "own" (another) compiler you can set this here too, e.g.:

```lua
-- define "own" compiler
if premake and premake.gcc then
	-- premake4
	premake.gcc.cc     = "/path/to/your/c_compiler"
	premake.gcc.cxx    = "/path/to/your/c++_ompiler"
	premake.gcc.ar     = "/path/to/your/ar"
elseif premake and premake.tools and premake.tools.gcc and premake.tools.gcc.tools then
	-- premake5
	premake.tools.gcc.tools.cc     = "/path/to/your/c_compiler"
	premake.tools.gcc.tools.cxx    = "/path/to/your/c++_compiler"
	premake.tools.gcc.tools.ar     = "/path/to/your/ar"
	-- this seems to be necessary in order to have the compiler paths set in the generated Makefile
	function premake.tools.gcc.gettoolname(cfg, tool)
		return premake.tools.gcc.tools[tool]
	end
end
```

## NaoTH-Project ##
To work with the actual project, checkout the latest version of the NaoTH project
  - `git clone https://github.com/BerlinUnited/NaoTH-2015.git`

 Afterwards change to the `NaoTHSoccer/Make` directory and execute the following commands:

  - `./generate.qtc.sh` to create Qtc project files
  - `premake5 --protoc gmake` to create protobuf files and Makefiles
  - `cd ../build && make SimSpark` to create the executable for the simspark simulation
  - `./compileGame.sh` to compile the naoth project for the robot

If everything is executed without an error, you can start developing new features!

### Hints ###
- in order to execute the projects (DummySimulator/LogSimulator/SimSpark) anywhere, you can set the environment variable `NAOTH_CONFIGDIR` to your `NaoTHSoccer/Config/` path; eg.  
```export NAOTH_CONFIGDIR=/path/to/NaoTHSoccer/Config/```
- in order to speedup the compile time you can do the following:
  - append `-j 4` to every `make` call
  - set the default numbers of cores `make` should use in your `.bashrc` or `.profile`: `export MAKEFLAGS='-j 4'` 
  - set `ccache` as your default project compiler as descibred above in *"(optional) Manual Path configuration"*, eg.: `premake.tools.gcc.tools.cc = "ccache gcc"`
  - use `ccache` by default

## Other tools ##
We use different tools with our project:
1. **XabslEditor**
  - For editing and compiling the robots behavior
  - clone: `git clone https://github.com/BerlinUnited/xabsleditor.git`
  - load the Netbeans project from `xabsleditor` and run the application
  - manual (after the project was loaded once with netbeans):
    - change dir `cd xabsleditor`
    - `ant -f ./ -Dnb.internal.action.name=rebuild clean jar`
    - run: `java -jar dist/xabsleditor.jar`
2. **RobotControl**
  - For controlling, modify and analyze the nao robot
  - load the Netbeans project from `RobotControl/RobotControlGUI` and run the application
    - File->Import Project `<ProjectDir>`/Naoth-Repo/RobotControl/JFXPlugins
    - File->Import Project `<ProjectDir>`/Naoth-Repo/RobotControl/RobotConnector
    - File->Import Project `<ProjectDir>`/Naoth-Repo/RobotControl/RobotControlGUI
  - manual (after the project was loaded once with netbeans):
    - compile: `ant -f RobotControl/RobotControlGUI -Dnb.internal.action.name=rebuild clean jar`
    - run: `java -jar RobotControl/RobotControlGUI/dist/RobotControlGUI.jar`
3. **NaoSCP**
  - For deploying and setup of the nao robot
  - load the Netbeans project from `NaoSCP` and run the application
    - File->Import Project `<ProjectDir>`/Naoth-Repo/NaoSCP
  - manual (after the project was loaded once with netbeans):
    - compile: `ant -f NaoSCP -Dnb.internal.action.name=rebuild clean jar`
    - run: `java -jar NaoSCP/dist/NaoSCP.jar`
4. **Simspark**
  - to run a simulated version of our naoth project
  - SimSpark-SPL repository https://github.com/BerlinUnited/SimSpark-SPL
     (the description for installation can be found in `trunk/spark/INSTALL` and `trunk/rcssserver3d/INSTALL`)
    - or download a precompiled AppImage [here](https://www2.informatik.hu-berlin.de/~naoth/ressources/simulator/), make it executable and run it
   - Simspark Control Keys: [Simspark Wiki](http://simspark.sourceforge.net/wiki/index.php/Monitor)
5. **Python**
 - We use python 3.x to analyze our logfiles.  
 - Install python,pip,numpy, matplotlib and setuptools via the package manager. And then install protobuf via pip  
 - Additionally you need to install the naoth package.  
   - run `pip install -e naoth` in the `<repository>/Utils/py` this will install protobuf as well  
 - **Note** in Ubuntu 16 Python 2.7 has to be manually installed with `apt-get install python`  

## Setup for NaoSMAL ##
If you want compile the NaoSMAL lib, you need the naoqi toolchain (https://community.aldebaran.com/en/resources/software). 
`Download the C++ SDK 2.1.4 Linux32` and extract the files and put them somewhere "appropriate", e.g. to the `NaoTHToolChain/toolchain_nao` directory. Now you can add the path in your `projectconfig.user.lua` to the variable `AL_DIR`. For example:
```
AL_DIR = NAO_CTC .. "/naoqi-sdk-2.1.4.13-linux32/"
```