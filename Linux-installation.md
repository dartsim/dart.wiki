## Supported Platforms

We support Ubuntu 12.04 and 12.10 64 bit. At the same time we have a CI system that builds Dart on a 32 bit machine regularly. It says currently Dart is ![Build Status](https://api.travis-ci.org/golems/dart.png?branch=master) build status. 

## Introduction 

DART requires the following dependencies:

* OpenGL libraries
* libassimp3, libassimp-dev (>=3.0)
* libeigen3-dev
* libboost-all-dev (>=1.49)
* flann (>=1.8)
* libccd (>=1.4) 
* libfcl (>= 0.2.7, compiled with boost 1.49+) libraries

If you have any issues during installation refer the [[FAQ]] section.

We have an apt repo which can provide debian binaries for the i386 and amd64 architecture. Add the golems apt repository to your apt source by running the following command in a terminal:

    sudo sh -c 'echo "deb http://dart.golems.org/apt golems-sim main" > /etc/apt/sources.list.d/golems.list'

## Install Dependencies

The base dependencies are provided by Canonical repositories that Ubuntu comes with. 

    sudo apt-get install freeglut3 freeglut3-dev libglu1-mesa-dev libboost-all-dev cmake cmake-curses-gui libeigen3-dev libassimp3 libassimp-dev libxmu-dev libxi-dev libwxgtk2.8-dev libgtest-dev
    sudo apt-get install libtinyxml2-dev || sudo apt-get install libtinyxml-dev 

### From apt-repo

There are some dependencies (flann, libccd and libfcl) that we provide from our repository.

    sudo apt-get install flann libccd libfcl

### From source

If you have any problems with installing dependencies from the repositories, install them from source. We provide source installation for libtinyxml-dev, libtinyxml2-dev, assimp, flann, libccd and libfcl. These instructions are to install all of these from source, but you can choose to install only the ones you choose to. Optionally, you can install the "checkinstall" tool and replace each "sudo make install" with a "sudo checkinstall"; although the checkinstall tool requires human interaction, it will ensure that the package manager can be used to easily update or remove the libraries in the future.

    git clone git://github.com/golems/tinyxml2.git
    git clone git://github.com/golems/assimp.git
    git clone git://github.com/golems/flann.git
    git clone git://github.com/golems/libccd.git
    git clone git://github.com/golems/fcl.git
    cd tinyxml2; cmake .; make && sudo make install; cd ..
    cd assimp; cmake .; make && sudo make install ; cd ..
    cd flann; cmake . -DLATEX_OUTPUT_PATH="./latex_output" ; make && sudo make install ; cd ..
    cd libccd; cmake .; make && sudo make install ; cd ..
    cd fcl; cmake .; make && sudo make install ; cd ..

## Install Dart 

### From apt repo

    sudo apt-get install dart

### From source

To compile dart

    git clone git://github.com/golems/dart.git
    cd dart
    cmake . && make

To install/uninstall dart in your system 

    sudo make install
    sudo make uninstall

But we advise you to use `cpack`

    cpack -G DEB
    sudo dpkg -i *.deb

To uninstall Dart,

    sudo apt-get remove dart

## Extras

### Profiling code on Linux

To profile using `gprof` build with

    cmake -DCMAKE_BUILD_TYPE=Profile .

On termination, the program will automatically generate a `gmon.out` file.