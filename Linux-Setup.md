### Build Tools (Linux) ###
 1. Install the following software with your package manager of your distribution
   - Java (JDK) 8,(OpenJDK 9 doesn't work with Netbeans yet
   - JavaFX `sudo apt-get install openjfx` (if openjdk is installed, JavaFX ships with Oracle Java)
   - gcc, g++ and make: `sudo apt-get install build-essential`
   - cmake: `sudo apt-get install cmake`
   - zlib: `sudo apt-get install zlib1g-dev`
   - QtCreator: `sudo apt-get install qtcreator`

## External Dependencies ##
  - download the full naoth tool chain and extract it to your project directory  
  [NaoTHToolChain_Ubuntu64_493_2016_02_14.tar.xz](http://www2.informatik.hu-berlin.de/~naoth/ressources/toolchains/NaoTHToolChain_Ubuntu64_493_2016_02_14.tar.xz) - (unpack with: `tar -xkJf <Archiv>`)  
  - set up the pathes and compile libs
     - **easy:** run the `setup.sh`
     - **custom:** see below.
  - download the xabsl-compiler and extract it to `NaoTHToolChain/toolchain_native/extern`
   [xabsl-compiler](http://www2.informatik.hu-berlin.de/~naoth/ressources/toolchains/xabsl-compiler.zip)
  - switch to `<repository>/NaoTHSoccer/Make`  
    - run `premake4 qtc` to generate your Qt Creator project files  
      **Note:** the generated project files are in `<repository>/NaoTHSoccer/build`
    - open the files `NaoTHSoccer.creator` and `LogSimulator.creator`in QtCreator (open QtCreator with bash)
  - now you are ready to compile and run the project
    - newer glib versions may cause deprecated-declaration warnings. Add -Wno-deprecated-declarations to buildoptions in `<repository>/NaoTHSoccer/Make/premake4.lua` (line 109)

(optinal) Manual Path configuration  
  There are two possibilities to configure the needed paths: environment variables or config file. To set up the manual math configuration with a config file follow these steps:
  - download the template file [projectconfig.user.lua](http://www2.informatik.hu-berlin.de/~naoth/ressources/toolchains/projectconfig.user.lua)
  - copy it to the `<repository>/NaoTHSoccer/Make`
  - if a path is set to `nil` in `projectconfig.user.lua` it will be ignored, so, you have to set only those which you really need
  - **Note**: you have to copy this file to every repository

### Setup for NaoSMAL ###
If you want compile the NaoSMAL lib, you need the naoqi toolchain (https://community.aldebaran.com/en/resources/software). Extract the files and put them somewhere "appropriate", e.g. to the `NaoTHToolChain/toolchain_nao` directory.
Now you can add the path in your `projectconfig.user.lua` to the variable `AL_DIR`. For example:
```
AL_DIR = NAO_CTC .. "/naoqi-sdk-2.1.2.17-linux32/"
```

## QT - per GUI starten ##
Damit unter Ubuntu QTCreator die alle Pfade findet wenn man ihn nicht über eine bash Shell startet habe ich die Variablen  
NAO_CTC="/home/user/Naoth/NaoTHToolChain_Ubuntu64_493/toolchain_nao/"  
EXTERN_PATH_NATIVE="/home/user/Naoth/NaoTHToolChain_Ubuntu64_493/toolchain_native/extern/"  

in die etc/envrionment getan und den dort vorhandenen Systempfad mit  
/home/user/Naoth/NaoTHToolChain_Ubuntu64_493/toolchain_native/extern/bin:/home/user/Naoth/NaoTHToolChain_Ubuntu64_493/toolchain_native/extern/lib  

erweitert. Die entsprechenden Pfade sind natürlich bei jedem anders

Tools Setup
==========

### NetBeans ###
 1. Download and install *NetBeans* 
   - http://www.netbeans.org
   - **Note:** NetBeans is used for our Java-based projects, such as RobotControl, Motion Editor, XabslEditor.
   - **Note:** Additionally Java3D is needed for RobotControl to fully function

   - **Important** Don't use Netbeans from the package manager it's usually outdated
   - **Important** Select the Java Version you want to use during installation, otherwise Netbeans has problems finding java

   - The Java SE Version is sufficient and JUnit isn't needed
   - For the Video Analyzer Tool Java 8 is needed and in Windows the Windows Media Feature Pack needs to be installed (only if you have a N or KN Version of Windows)
 2. Clone XabslEditor Repo
	- link siehe repo
	- clone das Repo in `<ProjectDir>` mit RepoName XabslEditor
 3. Import Projects
 	- start Netbeans
 	- File->Import Project `<ProjectDir>`/Naoth-Repo/NaoSCP
 	- File->Import Project `<ProjectDir>`/Naoth-Repo/RobotControl/JFXPlugins
 	- File->Import Project `<ProjectDir>`/Naoth-Repo/RobotControl/RobotConnector
 	- File->Import Project `<ProjectDir>`/Naoth-Repo/RobotControl/RobotControlGUI
 	
## Python ##
   - We use python 2.7 to analyze our logfiles.
   - Install python,pip,numpy, matplotlib and setuptools via the package manager. And then install protobuf via pip
   - **Note** in Ubuntu 16 Python 2.7 has to be manually installed with `apt-get install python`

## Simulators ##
 1. SimSpark
   - SimSpark-SPL repository https://github.com/BerlinUnited/SimSpark-SPL
     (the description for installation can be found in `trunk/spark/INSTALL` and `trunk/rcssserver3d/INSTALL`)
   - Simspark Control Keys: [Simspark Wiki](http://simspark.sourceforge.net/wiki/index.php/Monitor)