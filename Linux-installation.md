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
* libfcl (>= 0.2.7, compiled with boost 1.48 in precise and 1.50 in quantal) libraries

If you have any issues during installation refer the [[FAQ]] section.

## Setup your sources.list 

We are changing the location of the sources. We will finalize it on Feb 20. Even then these lists should work.

### Ubuntu 12.04 

    sudo sh -c 'echo "deb http://dart.golems.org/aptnew precise main" > /etc/apt/sources.list.d/golems.list'

### Ubuntu 12.10

    sudo sh -c 'echo "deb http://dart.golems.org/aptnew quantal main" > /etc/apt/sources.list.d/golems.list'


## Installation

First, make sure your Debian package index is up-to-date:

    sudo apt-get update

Then install Dart with

    sudo apt-get install dart

## Installation from source

We provide source installation for libtinyxml-dev, libtinyxml2-dev, assimp, flann, libccd and libfcl. You can install the "checkinstall" tool and replace each "sudo make install" with a "sudo checkinstall"; although the checkinstall tool requires human interaction, it will ensure that the package manager can be used to easily update or remove the libraries in the future.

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
    cd fcl; cmake .; make && sudo make install ; cd ..
    cd dart; cmake .; make && sudo make install ; cd ..

## Un-installing Dart 

If you installed Dart from apt-repo

    sudo apt-get remove dart

If you installed it from source

    sudo make uninstall

## Extras

### Profiling code on Linux

To profile using `gprof` build with

    cmake -DCMAKE_BUILD_TYPE=Profile .

On termination, the program will automatically generate a `gmon.out` file.