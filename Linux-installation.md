## Supported Platforms

We support Ubuntu 32 and 64 bit 12.04 and 12.10 systems. At the same time we have a CI system that builds Dart on a 32 bit machine regularly. It says currently Dart is ![Build Status](https://api.travis-ci.org/golems/dart.png?branch=master) build status. 

## Dependencies

DART requires the following dependencies:

* OpenGL libraries
* libassimp3, libassimp-dev (>=3.0)
* libeigen3-dev
* libboost-all-dev (>=1.49)
* flann (>=1.8)
* libccd (>=1.4) 
* libfcl (>= 0.2.7, compiled with boost 1.46 in precise and 1.49 in quantal) libraries

If you have any issues during installation refer the [[FAQ]] section.

## Installing DART using the package manager

This approach is much faster, easier, and cleaner. It allows you to uninstall DART and all of its dependencies cleanly if required, and it goes a long way toward stopping bit rot as build systems change. This is the recommended way to install and develop with DART.

### Set up apt sources

#### Ubuntu 12.04 (Precise Pangolin)

    sudo sh -c 'echo "deb http://dart.golems.org/apt precise main" > /etc/apt/sources.list.d/golems.list'

#### Ubuntu 12.10 (Quantal Quetzal)

    sudo sh -c 'echo "deb http://dart.golems.org/apt quantal main" > /etc/apt/sources.list.d/golems.list'

### Install dependencies

Update the cache and the install dart. This will pull in all of the dependencies and ensure that your system will actually install dart when you compile it.

    sudo apt-get update
    sudo apt-get install dart

### Making changes in DART

To download the most recent DART source code

    git clone git://github.com/golems/dart.git

To compile dart

    cmake .
    make

To convert it into a debian package, and install the package

    ./auto.sh debs <precise/quantal>
    sudo dpkg -i *.deb (or the generated deb file)

To uninstall dart 

    sudo apt-get remove dart

## Extras

### Profiling code on Linux

To profile using `gprof` build with

    cmake -DCMAKE_BUILD_TYPE=Profile .

On termination, the program will automatically generate a `gmon.out` file.

### Install/Uninstall for expert users

The Dart CMake supports `sudo make install` and `sudo make uninstall` commands.

## Install GRIP
DART can be used on its own, but the easiest way to get started is by [installing GRIP](https://github.com/golems/grip/wiki/Linux-installation), a cross-platform user interface framework for developing applications that use DART.