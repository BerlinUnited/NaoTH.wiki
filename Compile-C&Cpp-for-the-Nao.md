## Manual approach ##
If you want to compile a small program (eg. for testing purpose) for the nao - without compilíng the whole naoth project - do as follow:

- implement the code you want to compile, eg. HelloWorld.cpp:
```
#include <iostream>
int main(){
  std::cout << "Hello World!" << std::endl;
  return 0;
}
```
- call the naoth-compiler and compile your program

  ` $NAO_CTC/compiler/bin/i686-berlinunited-linux-gnu-g++ HelloWorld.cpp -o helloworld -std=c++11`
  - doing so will compile your "HelloWorld.cpp" code into the "helloworld" program
  - also with enabled c++11 features
- now you can simply copy the compiled programm to the robot

  `scp helloworld nao@ip.of.the.nao:/home/nao`
- ... and execute it

  `./helloworld`


### Todo
show how to set the compilers via cmake

## Using the OpenNao Image ##  

Aldebaran provides a nao virtual machine with developer tools. This is used to compile the libraries found in the nao toolchain.  The opennao image can be downloaded from https://community.aldebaran-robotics.com  

To play the image [Virtualbox](https://www.virtualbox.org/wiki/Downloads) is needed. The username and password are both "nao". Sudo does not require any extra credentials but the password for su is "root".

**Connecting to VM**  
Connect to port 2222, for example with `ssh nao@localhost -p 2222`

**NOTE** This manual was adapted from: (http://doc.aldebaran.com/1-14/dev/tools/vm-setup.html)

### Updating Toolchains ###
The compiled lib should be moved to `<Toolchain folder>/toolchain_nao/extern/lib` and the contents of the include folder to `<Toolchain folder>/toolchain_nao/extern/include`. It is recommended to create a new subfolder inside `<Toolchain folder>/toolchain_nao/extern/include` for your libraries include files.  

Now the include paths must be updated in `NaoTHSoccer/Make/projectconfig.lua`. In this file search for `PATH:includedirs` and add the path to your includes.  

## Using Premake ##
Alternatively to the VM a new premake project can be created for the library and compiled like the naoth code for the robot.  


