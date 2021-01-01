## With NaoSCP ##
NaoSCP is a setup and deployment tool. It has primarily three tasks: (1)
initialize a new robot, e.g., copy libraries and scripts, (2) set the network
configuration and (3) deploy naoth binary and configurations to the robot.
All these tasks can be easily done on a command line as well, the main aim
for designing NaoSCP were simplification of the deployment process, ensured
backup of deployed binaries and reduction of the chance of mistakes during
setup in critical situations, e.g., before a game at the world championship. For more Information see the [2016 Teamreport](http://www2.informatik.hu-berlin.de/~naoth/docs/publications/technical/naoth-report16.pdf).

### Deployment Procedure ###

The deployment procedure is divided in two phases: in the first phase a
deployment directory is assembled containing all files and configurations to
be deployed as well as a deployment shell script; in the second phase this
package is copied to the robot and the deployment script is executed. Using
the Write to Stick button the deployment directory can be written to a target
path, e.g., a USB stick, or sent directly to the robot via scp using the Send to
Robot button. When a USB stick with a deployment directory is connected
to the robot, it is mounted automatically and the setup script is executed.
The begin and end of the deployment procedure are indicated by according
sounds. This way is preferred when deploying software on several robots,
e.g., setting up a team before a game.

[[https://github.com/BerlinUnited/NaoTH-2015/wiki/images/NaoSCP.png|alt=naoscp]]
**NaoSCP user interface**: The log panel on the right displays the status
of the deployment process. The left side contains the panels for the configuration
of the deployment / setup process: The Network panel configures the network
setup. In the NaoTH panel the relevant configurations can be adjusted for the deployed
binary, e.g., player numbers. The buttons in the left bottom tool bar trigger
particular deployment and setup actions like writing the network configuration
the the robot or copying a new binary to a deployment USB stick.

## Manual setup ##
Build the binaries for the Nao as described in [Generate Project Files and Build](Generate-Project-Files-and-Build). 
As the result you should have a library `naosmal.so` and an executable `naoth` in your `NaoTHSoccer/dist`.

### Copy the binaries on the robot ###
Connect to the robot as the user `nao` and copy both binaries to the directory `/home/nao/bin` on the robot.

On linux it is possible to mount the robots filesystem to the local machine and copy the files to the appropriate location. Therefore the `sshfs` application had to be installed and afterwards the filesystem can be mounted with:
```sh
sshfs nao@192.168.13.66:/ /path/to/local/mountpoint/
```

In general (linux/cygwin) the scp command can be used to copy files to the robot (to be executed in the directory `NaoTHSoccer/dist`):
```sh
scp ./naosmal.so nao@192.168.13.66:/home/nao/bin
scp ./naoth nao@192.168.13.66:/home/nao/bin
```
Copy the `Config` directory on the Nao to /home/nao/naoqi`, e.g.,
```sh
scp -r ./Config nao@192.168.13.66:/home/nao/naoqi
```
In the `/home/nao` create a symbolic link pointing to the config directory, i.e.,
```
cd /home/nao
ln -s ./naoqi/Config Config
```

### Copy the required libraries ###
Create a directory `/home/nao/lib`. Change to the directory `NaoTHToolChain\toolchain_nao\extern\lib` and copy the `*.so` libraries to the robot by:
```sh
scp ./*.so nao@192.168.13.66:/home/nao/lib
```
On the robot in the directory `/home/nao/lib` create the following link:
```
ln -s /home/nao/lib/libprotobuf.so libprotobuf.so.7
```
No finally we have to register our new lib directory so it can be found. For that switch to the superuser mode:
```sh
su
```
The password is `root`. And run
```sh
nano /etc/ld.so.conf
```
Add the path to the new lib directory, i.e., `/usr/local/lib`.
Press **CTRL+X** to close and save the file.
Leave the superuser mode by typing
```
exit
```


### Adjust the NaoQi config ###
To let naoqi load our binaries correctly we have to adjust **two** config files which are both called `autoload.ini` but are located at different locations.
Connect to the robot with ssh:
```sh
ssh nao@192.168.13.66
```
Stop the naoqi
```sh
nao stop
```
Adjust the user `autoload.ini` by running
```
nano naoqi/preferences/autoload.ini
```
In the section `[user]` add the path to the `libnaosmal.so`, i.e.,
```
/home/nao/bin/libnaosmal.so
```
Press **CTRL+X** to close and save the file.
Now switch to the superuser by typing
```
su
```
The password is `root`. Now run
```
nano /etc/naoqi/autoload.ini
```
Here comment all the default modules by putting a `#` in front of each line. The only modules enabled should be `albase` and `dcm_hal`.
Press **CTRL+X** to close and save the file.
Leave the superuser mode by typing
```
exit
```
After the modifications your files should look like listed in the next section **Configs**.
Switch to your home directory with
```
cd
```
Now restart the naoqi with
```sh
nao start
```
After a few seconds you should see the ears of the robot rotating, which means NaoSMAL is active.
Now you can start the `naoth` from the home directory, i.e.,
```
./bin/naoth
```
You should see the output of the naoth and the ears should stop rotating.
Now you can connect to the robot with RobotControl etc.

## Configs - NAOqi 2.1 [ NAO V5 & V4 ] ##
After the modification your files should look somehow like this:
```sh
# autoload.ini
#
# Use this file to list the cross-compiled modules that you wish to load.
# You must specify the full path to the module, python module or program.

[user]
#the/full/path/to/your/liblibraryname.so  # load liblibraryname.so
/home/nao/bin/libnaosmal.so

[python]
#the/full/path/to/your/python_module.py   # load python_module.py

[program]
#the/full/path/to/your/program            # load program
```
and
```sh
# Here is the list of modules loaded in NaoQi core process.

# Uncomment the urbistarter line to use URBI on Nao.
# Add your own modules at the end of the list.

# On the robot, first copy the file from /opt/naoqi/preferences/
# to /home/nao/naoqi/preferences and modifiy
# /home/nao/naoqi/preferences/autoload.ini
# (your modules should then be in /home/nao/naoqi/lib/naoqi)

[core]
albase
#framemanager

[extra]
dcm_hal
#alresourcemanager
#sensors
#robotmodel
#motion
#redballtracker
#facetracker
#motionrecorder
#leds
#videoinput
#redballdetection
#facedetection
#visionrecognition
#landmarkdetection
#visiontoolbox
#audiodevice
#audioout
#audioin
#mecalogger
#pythonbridge
#sentinel
#launcher
#allaser
#behaviormanager
#albonjour
#infrared
#altelepathe
#store
#urbistarter
```
