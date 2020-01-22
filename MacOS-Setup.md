**NOTE: This guide is experimental and might not work on your mac**
## Compile the project (macOS) ##
Install the following software with the package manager of your choice 
(examples given in [MacPorts](http://www.macports.org))
  - [Java (JDK) 8](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
  - gcc, g++ and make: `xcode-select --install`
  - cmake: `sudo port install cmake`
  - zlib: `sudo port install zlib`
  - glib2: `sudo port install glib2`
  - opencv: `sudo port install opencv`
    **Note:** MacPorts already installs opencv 3.2 or higher, but we need version 3.1.
    That is why you need to execute the following commands instead:
    - `cd /tmp`
    - `git clone --single-branch https://github.com/macports/macports-ports`
    - `cd macports-ports`
    - `git checkout e5594bd1cae69afb0dcba118cb0f842ff37bef41`
    - `cd graphics/opencv`
    - `sudo port install`
  - [premake5](https://premake.github.io/download.html)


To compile the project, now do the following:

1. download the latest full NaoTH toolchain and extract it to your project directory  
  [NaoTHToolChain_Ubuntu64_xxx_xxx_xx_xx.tar.xz](http://www2.informatik.hu-berlin.de/~naoth/ressources/toolchains/) (unpack with: `tar -xzf <archive>`)  
2. run `setup.sh`
  - skip glib and opencv, those two are installed by your preferred package manager (MacPort's for example)
  - skip sfsexp, we will have to install it manually next

  **Note:** if you're using a shell other than bash, copy NaoTH environment variables to the config file of your preferred shell
3. download [sfsexp](https://sourceforge.net/projects/sexpr/) and install
  - unpack the archive (`tar -xzf <archive>`)
  - `./configure`
  - `make`
  - `sudo make install`
  - go to `/usr/local/include` and `sudo mkdir sfsexp`
  - `sudo mv sexp* sfsexp/`
  - go to `/usr/local/lib/` and `sudo mv libsexp.a libsfsexp.a`

4. download the [xabsl-compiler](http://www2.informatik.hu-berlin.de/~naoth/ressources/toolchains/xabsl-compiler.zip) and extract it to `NaoTHToolChain/toolchain_native/extern`
   
5. switch to `<repository>/NaoTHSoccer/Make`  
  - download the template file [projectconfig.user.lua](http://www2.informatik.hu-berlin.de/~naoth/ressources/toolchains/projectconfig.user.lua)
  - copy the template file to `<repository>/NaoTHSoccer/Make`
  - edit the template file `projectconfig.user.lua`:
    - uncomment the respective lines at the bottom of the file:
      - `if PLATFORM == "Nao" then` 
      - `else` and `end` 
      - `PATH:includedirs..` and `PATH:libdirs..` (only the ones in the else block)
    - add the following paths to `PATH:includedirs`: (separate paths with commas, e.g. `PATH:includedirs{"path1", "path2"}`)
      - `NaoTHToolChain/toolchain_native/extern/include/`
      - `NaoTHToolChain/toolchain_nao/extern/include/`
      - `/opt/local/include/glib-2.0/`
      - `/opt/local/lib/glib-2.0/include/`
      - `/opt/local/include/`
      - `/usr/local/include/`
      - `/System/Library/Frameworks/JavaVM.framework/Headers/`
    - add the following paths to `PATH:libdirs`:
      - `NaoTHToolChain/toolchain_native/extern/lib/`
      - `NaoTHToolChain/toolchain_nao/extern/lib/`
      - `/opt/local/lib/`
      - `/usr/local/lib/`
    
    **Note:** if glib2, opencv or sfsexp have been installed to a different path, you need to change it accordingly, of course
  - run `premake5 gmake2` if you wish you use make
  - run `premake5 xcode4` if you wish to use Xcode
  - run `premake5 qtc27` if you wish to use QT Creator 

  **Note:** the generated make/project files are in `<repository>/NaoTHSoccer/build`
6. compile everything via `make`, in Xcode or in QT Creator

## Install SimSpark ##
Install the following software with the package manager of your choice 
(examples given in [MacPorts](http://www.macports.org))
 - SDL: `sudo port -s install libsdl`
 - devIL: `sudo port -s install libdevil`
   - The build will fail. When it fails, go to
`/opt/local/var/macports/build/_opt_local_var_macports_sources_rsync.macports.org_release_tarballs_ports_devel_libdevil/libdevil/work/devil-1.7.8/src-IL/src`
   - inside `il_jp.c` search for every occurence of `uchar` and change it to `unsigned char` (newer versions of libdevil use the file 'il_jp2.c' instead of 'il_jp.c')
   - now type `sudo port -s install libdevil` again
 - freetype2: `sudo port install freetype`
 - boost: `sudo port -s install boost`
 - wxWidgets-3.0: `sudo port -s install wxWidgets-3.0`
 - doxygen: `sudo port install doxygen`
 - latex2html: `sudo port install latex2html`

Build the following software as described:

1. Download the source files:
 - [ruby](https://cache.ruby-lang.org/pub/ruby/2.4/ruby-2.4.0.tar.gz)
 - [jpeg-8](http://www.ijg.org/files/jpegsr8.zip)
 - [ODE](https://sourceforge.net/projects/opende/files/latest/download?source=files)
 - [ImageMagick](https://www.imagemagick.org/download/ImageMagick.tar.gz)

2. Unpack the files, go inside each folder and `./configure` then `make` and when the build succeeds, `sudo make install`.

**Note**: You might install ImageMagick via `sudo port install ImageMagick`. But it is not tested.

Now you are ready to build and install SimSpark:

1. Clone the [SimSpark-SPL](https://github.com/BerlinUnited/SimSpark-SPL) repository. 
2. Go inside the `<SimSpark-SPL-Dir>/trunk/spark` and `<SimSpark-SPL-Dir>/trunk/rcssserver3d` folders and `mkdir build`.
3. Inside the build folder, type `cmake ..` and `make` afterwards. When the build succeeds `sudo make install`.

- Simspark Control Keys: [Simspark Wiki](http://simspark.sourceforge.net/wiki/index.php/Monitor)

**Note**: You might need to enable double precision somewhere when installing SimSpark.
 