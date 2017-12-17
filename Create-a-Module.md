This is a short tutorial on how to create a new Cognition module in the NaoTH project.  
**Note:** the best way to create a new module is to copy an existing one and to clean out everything you don't need.

## Step 1: Create *.h/*.cpp files ##
Open the directory `NaoTHSoccer/Source/Core/Cognition/Modules` and choose the *category* for your new module, e.g., `Experiment`. Create a new directory with the name of your new module, e.g., `NaoTHSoccer/Source/Core/Cognition/Modules/Experiment/MyModule`. Within this new directory create two new files `MyModule.h`and `MyModule.cpp` with the following content:

##### MyModule.h #####
```cpp
/**
* @file MyModule.h
*/

#ifndef _MyModule_H
#define _MyModule_H

#include <ModuleFramework/Module.h>
#include <Representations/Infrastructure/FrameInfo.h>

BEGIN_DECLARE_MODULE(MyModule)
 REQUIRE(DataA)
 PROVIDE(DataB)
END_DECLARE_MODULE(MyModule)

class MyModule: public MyModuleBase
{
public:
 MyModule();
 ~MyModule();

 virtual void execute();
};

#endif  /* _MyModule_H */

```


##### MyModule.cpp #####
```cpp
/**
* @file MyModule.cpp
*/

#include "MyModule.h"

MyModule::MyModule()
{
  // initialize some stuff here
}

MyModule::~MyModule()
{
  // clean some stuff here
}

void MyModule::execute()
{
  // do some stuff here
  getDataB().x = getDataA().y + 1;
}

```

##### DataA.h/DataB.h #####
```cpp

class DataA
{
public: 
  DataA(){}

  int y;
};

class DataB
{
public: 
  DataB(){}

  int x;
};

```


## Step 2: Register your Module ##
Open the file `NaoTHSoccer/Source/Core/Cognition/Cognition.cpp`. Include the header of your module, e.g., 
```cpp
#include "Modules/Experiment/MyModule/MyModule.h"
```
Register your module by adding the following line in the `init` method
```cpp
REGISTER_MODULE(MyModule);
```
**Note:** the order of the registration defines the order of the execution of the modules. Make sure your module is executed in the correct order.

## Step 3: Regenerate the Project ##
Close your IDE and regenerate the project files as described in [Generate Project Files](Setup/Generate-Project-Files-and-Build.md).

## Step 4: Activate the Modul ##  
edit the modules.cfg files in your branch to activate the the newly generated module  
TODO: better description, when and when not to do this
