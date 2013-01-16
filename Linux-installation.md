### Supported Platforms

1. Debian Ubuntu 12.04 LTS 64 bit

### Pre-requisites 

DART requires OpenGL libraries, assimp, Eigen3, Boost, Flann, ccd and FCL libraries. It also requires other dependencies (tinyxml2, gflags, glogs, assimp), but they are compiled as a part of the make process.

To install OpenGL and Boost libraries:

    sudo apt-get install freeglut3 freeglut3-dev libglu1-mesa-dev libboost-all-dev cmake cmake-curses-gui libeigen3-dev libassimp3 libassimp-dev

### Install from Debian binaries

For 32 bit,

    wget http://dart.golems.org/downloads/libccd-1.4.2.1-i386.deb
    wget http://dart.golems.org/downloads/libfcl-0.2.7-i386.deb
    wget http://dart.golems.org/downloads/flann-1.8.3-i386.deb
    wget http://dart.golems.org/downloads/dart-2.1.0-i386.deb
    sudo dpkg -i dart-2.1.0-i386.deb

For 64 bit,

    wget http://dart.golems.org/downloads/libccd-1.4.2.1-amd64.deb
    wget http://dart.golems.org/downloads/libfcl-0.2.7-amd64.deb
    wget http://dart.golems.org/downloads/flann-1.8.3-amd64.deb
    wget http://dart.golems.org/downloads/dart-2.1.1-amd64.deb
    sudo dpkg -i dart-2.1.1-amd64.deb

### Install from source using CMake

    cd dart 
    cmake .
    ccmake .

Press 'c' and 'g' to configure and generate the new Makefile.

### Make and Install

Make should compile all the required dependencies, the main source code and unit-tests. To use DART with other libraries, you have to install it in your system. 

    make
    sudo make install 

You should now be able to run the sample applications included in the DART package

Optionally, to get a more cleaner install do a checkinstall

    sudo checkinstall