NaoTH Setup
==========
This setup routine was tested with Windows 7, Windows 8.1, Ubuntu 16.04.1 LTS(64bit), Arch Linux

[Windows Setup](Windows-Setup)

[Linux Setup](Linux-Setup)

[MacOS Setup](MacOS-Setup)

---------
Clang Setup:
To use clang for compiling the code for nao install clang for your operating system and modify `compileNao.sh` line 18:  
```bash
premake5 --platform=Nao --Test gmake2 --clang
```

