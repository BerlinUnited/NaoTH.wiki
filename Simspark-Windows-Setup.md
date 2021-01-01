## (1) Use WSL 2 + Appimage
**Install required packages in Ubuntu WSL:**  
- `sudo apt install libglu1`
- `sudo apt install liblcms2-dev`
- `sudo apt install mesa-utils`

**Install X-Server in Windows:**  
- Install [VcXsrv Windows X Server](https://sourceforge.net/projects/vcxsrv/)

**Setup X-Server connection:**
- run `export DISPLAY=$(cat /etc/resolv.conf | grep nameserver | awk '{print $2}'):0` inside your WSL console. You can also add this line to your .bashrc file.
- start x-server with -ac, that makes sure to disable the access control. Alternatively there might be checkbox dialog when running VcXsrv via XLaunch.

**Run Simspark:**  
- download one of the precompiled AppImages with the -gl Flag in the name: https://github.com/BerlinUnited/SimSpark-SPL/releases
- make the AppImage executable `chmod a+x ./Linux.Simspark_v*.AppImage`
- run simspark by excuting the appimage file

## (2) Use prebuild binaries ##
   - Download [Simspark](http://www2.informatik.hu-berlin.de/~naoth/ressources/simulator) and extract it to `<NaoTH-Projekt>/Simspark` 
       - use SimsparkSPL 07.exe
   - copy naosoccerspl.rb to `C:\Users\<usr>\.simspark`
   - change `addSoccerVar('SayMsgSize', 128)` to `addSoccerVar('SayMsgSize', 1024)`
   - start the Simpark Simulator by running SimSparkSPL.bat inside the extracted folder
   - see how to use Simspark [here](https://gitlab.informatik.hu-berlin.de/berlinunited/NaoTH-2018/wikis/SimsparkTutorial)

   
## (3) Compile Simspark ##

This guide is based on the official docs from the Simspark Wiki. 

The sources for our version of simspark are in the [Simspark SPL Repo](https://github.com/BerlinUnited/SimSpark-SPL).

I tested it with Windows 8.1, Visual Studio 2010 SP1, Cmake 3.7.1

### Getting the libraries ###
All libraries should be unpacked in C:\library. This enables Cmake to find the libraries automatically.

1. Ruby
    - Download from Ruby for windows download page and unzip to C:\library\ruby. Make sure it contains include/ folder!
    - I downloaded ruby-1.8.7-p330-i386-mswin32.zip  
    - Comment lines 1, 2 and 3 in file C:\library\ruby\lib\ruby\1.8\i386-mswin32\config.h: 
` //#if _MSC_VER != 1200`  
 `//#error MSC version unmatch: _MSC_VER: 1200 is expected.`  
 `//#endif</code>`

2. Boost Library
    - Download Boost library 1.50.0 or higher. 
    - I downloaded https://sourceforge.net/projects/boost/files/boost/1.55.0/boost_1_55_0.zip/download
    - Unzip Boost to directory C:\library\boost
    - Run bootstrap.bat in C:\library\boost to create the b2 tool. 
      - The VS2010 Compiler has to be in the path for this. Add Compiler to Path by exectuting `path=%path%;C:\Program Files\Microsoft Visual Studio 10.0\VC\bin\`  
    - run `b2 install --b2 install --toolset=msvc-10.0 --prefix=C:\library\boost --with-regex --with-thread --with-date_time --with-filesystem --with-chrono `
      - It created libraries in C:\library\boost\lib\  

3. ODE library
    - Download [ODE library 0.11.1](https://sourceforge.net/projects/opende/files/ODE/0.11.1/ode-0.11.1.zip/download) and unzip to the C:\library\ode.  
    -  copy a newer version of premake4.exe to C:\library\ode\build, otherwise you cant generate projects for visual studio 2013 You can get a newer version from the [official website](https://premake.github.io/download.html)  
    -  Run `premake4 vs2010` in C:\library\ode\build to create the ODE VS2010 project
    -  Open project C:\library\ode\build\vs2010\ode.sln
    - Set up Build->Configuration Manager->Active solution configuration->ReleaseSingleDLL (You can also select ReleaseDoubleDLL if you want to compile ODE with double precision)
    - Compile

4. DevIL library
     - Download [DevIL SDK library](http://openil.sourceforge.net/download.php) (actual 1.7.8) for Windows and unzip to the C:\library\devil  
     - I used DevIL 1.8.9 32.bit without unicode  


5. Freetype2 library
    - Download [Freetype2](http://gnuwin32.sourceforge.net/packages/freetype.htm) (complete package, actual 2.3.5.1) and install to C:\library. 

6. SDL library
    - Download [SDL 1.2.x library](https://www.libsdl.org/download-1.2.php) (Development Libraries -> Win32 -> SDL-devel-1.2.14-VC8.zip) and unzip to the C:\Library\SDL

7. zlib library
    - Download the [zlib 1.2.3 Complete package](http://gnuwin32.sourceforge.net/packages/zlib.htm) and install to C:\library. 

8. QT
   - Download [QT 4.8.4](https://download.qt.io/archive/qt/4.8/4.8.4/) and install it somewhere

### Configuring CMake for Spark ###
I used the GUI Version of CMake. You have to compile two project: spark and rcssserver3d. You need to compile spark first. In CMake set the source path to `<Path to SimSpark-SPL Repo>/spark` and the build path to `<Path to SimSpark-SPL Repo>/spark/build`

- Set the path to the Ruby lib  
- Set the paths to the boost libs. 
  - For some reason CMake never found them automatically
- Make sure `SDL_Library` is set to `C:/library/SDL/lib/x86/SDL.lib` and not to SDL.dll
- Make sure all the QT paths are set to the correct version. If you have Anaconda Python installed on your system this is not the case and you have to set all QT Paths manually.
- Configure and Generate.

### Compile Spark ### 
- Open the generate .sln file with admin privileges.
- Make sure to compile for Release
- Unload the inputtest and fonttest projects (right click-> unload project)
- Set Target Extension for the carbon project to lib and Configuration Type to .lib as well. This is needed since other project want to link against carbon.lib
- After compilation compile carbon again as dll
- Build Install target. (Needs Admin privileges) 

### Configuring CMake for rcssserver3d ###
In CMake set the source path to `<Path to SimSpark-SPL Repo>/trunk/rcssserver3d ` and the build path to `<Path to SimSpark-SPL Repo>/trunk/rcssserver3d /build`

- Should not make any problems at this stage
- Configure and Generate.


### Compile Spark ### 
- Make sure to compile for Release
- Build the All_Build target
- Build Install target. (Needs Admin privileges) 

