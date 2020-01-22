Threre are currently three possibilities to install/using simspark in linux:

- if your're using Ubuntu: add PPA and install simspark via its package manager
- download the AppImage
- compile it yourself

## (1) Ubuntu PPA

see https://github.com/BerlinUnited/SimSpark-SPL
```shell
sudo add-apt-repository ppa:xu-informatik/simspark-spl
sudo apt-get update
sudo apt-get install rcssserver3d-spl
```

## (2) AppImage
- download one of the precompiled AppImage: https://www2.informatik.hu-berlin.de/~naoth/ressources/simulator/
- make the AppImage executable `chmod a+x ./Simspark_v*.AppImage`
- execute AppImage via double click or `./Simspark_vX.Y.Z.AppImage`
   - replace 'X.Y.Z' with the downloaded version

_NOTE: AppImages with an '-naoth-X' suffixed version are "modified" Simspark versions. It is recommended to use the latest available naoth-version._

## (3) From Source
_Last testet on Ubuntu 16.10 in 2017._

```shell
sudo apt install git cmake cmake-curses-gui ruby2.3-dev libfreetype6-dev libboost-dev libboost-thread-dev libboost-system-dev libboost-regex-dev libboost-date-time-dev libboost-chrono-dev libwxgtk3.0-dev libode-dev libsdl1.2-dev libdevil-dev qt4-default qt4-qmake

git clone https://github.com/BerlinUnited/SimSpark-SPL.git

cd SimSpark-SPL/trunk/spark
mkdir build
cd build
cmake ..
make
make install

cd ../../rcssserver3d/
mkdir build
cd build
cmake ..
make
make install
```

- if cmake reports errors of unrecognized libraries, use ccmake (or gui) to set the paths to the libraries manually
- if simspark segfaults on exit: http://superuser.com/questions/350134/simspark-and-rcssserver-report-undefined-symbol-sdl-init

## Additional Notes

- simspark creates some configuration files in the $HOME directory (`$HOME/.simspark/`)
- modifications to those files are applied after simspark is (re-)started
- there are some more configuration files in the AppImage, in order to overwrite them, create/copy the configuration file to the `$HOME/.simpark` directory and change the configuration accordingly
  - e.g. to change the allowed TeamComm message size:
    - start the AppImage
    - copy the `/tmp/.mount_Simspa????/share/simspark/naosoccerspl.rb` to `$HOME/.simpark`
    - and change `addSoccerVar('SayMsgSize', 256)` to an appropiate value