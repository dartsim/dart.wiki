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

The following instructions will download the most recent DART source code, compile it into a debian package, and install the package, replacing the one that you installed from the repositories in the last step. The make, cpack, and dpkg steps will take any changes you made to DART and install them.

    git clone git://github.com/golems/dart.git
    cd dart; mkdir -p build; cd build; cmake ..; make && cpack -G DEB && sudo dpkg -i *.deb; cd ..;

## Installing DART using the source

We provide source installation for libtinyxml-dev, libtinyxml2-dev, assimp, flann, libccd and libfcl. You may replace the `sudo make install` steps below with `sudo checkinstall` if you install the checkinstall package using aptitude; this will make the install slightly cleaner, though still not as clean as if you'd installed from the repositories.

    git clone git://github.com/golems/tinyxml2.git
    git clone git://github.com/golems/assimp.git
    git clone git://github.com/golems/flann.git
    git clone git://github.com/golems/libccd.git
    git clone git://github.com/golems/fcl.git
    git clone git://github.com/golems/dart.git
    cd tinyxml2; cmake .; make && sudo make install; cd ..
    cd assimp; cmake .; make && sudo make install ; cd ..
    cd flann; cmake . -DLATEX_OUTPUT_PATH="./latex_output" ; make && sudo make install ; cd ..
    cd libccd; cmake .; make && sudo make install ; cd ..
    cd fcl; git checkout origin/cmake .; make && sudo make install ; cd ..
    cd dart; cmake .; make && sudo make install ; cd ..

## Uninstalling Dart 

If you installed Dart using `apt-get` or `checkinstall`:

    sudo apt-get remove dart

If you installed it using `make install`:

    sudo make uninstall

## Extras

### Profiling code on Linux

To profile using `gprof` build with

    cmake -DCMAKE_BUILD_TYPE=Profile .

On termination, the program will automatically generate a `gmon.out` file.

## Install GRIP
DART can be used on its own, but the easiest way to get started is by [installing GRIP](https://github.com/golems/grip/wiki/Linux-installation), a cross-platform user interface framework for developing applications that use DART.