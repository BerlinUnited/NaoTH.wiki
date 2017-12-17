Building your own cross compiler
================================

**General Advice: the paths are examples and can be modified to your own
needs**

Supported operating systems
---------------------------

Building the cross compiler was tested under Ubuntu 12.10 64 Bit. It
might work under Windows 7 using Cygwin 1.7.x but the current cross
compiler for Windows was cross compiled on Linux. Under Windows it would
be necessary to enable the feature of using a case-sensitive
NTFS-filesystem (the corresponding registry entry is described in the
[Cygwin
documentation](http://cygwin.com/cygwin-ug-net/using-specialnames.html)).

Building cross compiler
-----------------------

\* Download crosstool-NG version 1.18.0 from
http://crosstool-ng.org/download/crosstool-ng/crosstool-ng-1.18.0.tar.bz2
and unzip it (e.g. under /tmp/crosstool-ng)

\* Build and install it

    cd /tmp/crosstool-ng
    ./configure --prefix=/home//opt/crosstool-ng/
    make
    make install
    export PATH="${PATH}:/home//opt/crosstool-ng//bin"

-   download the attached configuration unzip it folder it into
    `/home/<username>/x-tools/`
-   open a terminal and change the working directory to the unzipped
    folder
-   run `ct-ng menuconfig`
-   choose "Load alternative configuration" and confirm loading the
    `.config`
-   make sure the config was loaded by checking the "Toolchain options"
    that the vendor string is "naoth"
-   exit
-   run `ct-ng build` and wait
-   the final cross-compiler will be located under
    `/home/<username>/x-tools/i686-naoth-linux-gnu`


