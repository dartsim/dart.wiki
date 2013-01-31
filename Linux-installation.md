## Supported Platforms

1. Debian Ubuntu 12.04 LTS 64 bit

## Introduction 

DART requires OpenGL libraries, assimp (>=3.0), eigen3, boost (>=1.49), flann (>=1.8), ccd (>=1.4) and fcl (>= 0.2.7, compiled with boost 1.49+) libraries. Debian installers for these can be accessed through our apt-repo or [download](http://dart.golems.org/) page. A sample repository contains example programs for using this simulator.

If you have any issues refer the [[FAQ]] section.

## Install

No matter if you install with apt or from source you'll need some external libraries

    sudo apt-get install freeglut3 freeglut3-dev libglu1-mesa-dev libboost-all-dev cmake cmake-curses-gui libeigen3-dev libassimp3 libassimp-dev libxmu-dev libxi-dev libwxgtk2.8-dev libgtest-dev libtinyxml-dev libtinyxml2-dev

### From apt repo

We have an apt repo which can provide debian binaries for the amd64 architecture. Add the following repo to your apt source

    deb http://dart.golems.org/apt golems-sim main

Then you can update apt-get and install 
    
    sudo apt-get update
    sudo apt-get install flann libccd libfcl

And finally install dart using

    sudo apt-get install dart 

### From source

Install prerequisites as above. Get the source code from git using

    git clone git://github.com/golems/dart.git

Set up a build directory so that cmake output doesn't get mixed in with source code:

    cd dart
    mkdir build
    cd build

Invoke cmake and then make the project

    cmake ..
    make

You should now have a working DART library. It's time to install it. We'll use cpack to build a debian package out of the library, which will make it easier to uninstall old versions when it's time to update the library.

    cpack -G DEB
    sudo dpkg -i dart-<version>-<arch>.deb

DART is now installed on your system Since it's installed as a deb instead of from a makefile, you can easily remove it using the package manager.

    sudo apt-get remove dart

## Profiling code on Linux

To profile using `gprof` build with

    cmake -DCMAKE_BUILD_TYPE=Profile .

On termination, the program will automatically generate a `gmon.out` file.