## Supported Platforms

We support Ubuntu 32 and 64 bit 12.04 and 12.10 systems. At the same time we have a CI system that builds Dart on a 32 bit machine regularly. It says currently Dart is ![Build Status](https://api.travis-ci.org/golems/dart.png?branch=master) build status. 

## Dependencies

DART requires the following dependencies:

* OpenGL libraries
* libassimp3, libassimp-dev (>=3.0)
* libeigen3-dev
* libboost-all-dev (=1.46 if precise or =1.49 if quantal)
* flann (>=1.8)
* libccd (>=1.4) 
* libfcl (>=0.2.7, compiled with boost 1.46 in precise and 1.49 in quantal) libraries
* urdfdom_headers : Available [here](https://bitbucket.org/osrf/urdfdom_headers) 
* urdfdom : Available [here](https://bitbucket.org/osrf/urdfdom) . This depends on [console_bridge](https://github.com/ros/console_bridge), so you might have to install it first (ROS independent package)

If you have any issues during installation refer the [[FAQ]] section.

## Installing and developing on DART

### Set up apt sources

#### Ubuntu 12.04 (Precise Pangolin)

    sudo sh -c 'echo "deb http://dart.golems.org/apt precise main" > /etc/apt/sources.list.d/golems.list'

#### Ubuntu 12.10 (Quantal Quetzal)

    sudo sh -c 'echo "deb http://dart.golems.org/apt quantal main" > /etc/apt/sources.list.d/golems.list'

#### Setup your keys

    wget http://dart.golems.org/dart.key
    sudo apt-key add dart.key

## Install dependencies

Update the cache and the install dart. This will pull in all of the dependencies and ensure that your system will actually install dart when you compile it.

    sudo apt-get update
    sudo apt-get install dart

Dart is now installed and you should be able to use it for simulation.

### Making changes in DART

If GRIP or the grip-samples fail to build, or if you want to make changes to DART yourself, you will need to download the source and use it to build and install your own debian packages. 

First, install dependecies. Then download the most recent DART source code

    git clone git://github.com/dartsim/dart.git

You can leave this alone to get a clean and up-to-date version of dart, or you can make any changes you find necessary. To compile dart

    cd dart
    mkdir build
    cd build
    cmake ..
    make

To build a debian package and install it

    ../auto.sh debs <precise/quantal>
    sudo dpkg -i *.deb (or the generated deb file)

This will safely replace the package that you previously installed using apt-get. It will include any changes you made to DART. To uninstall, run

    sudo apt-get remove dart

## Extras

### Build flags on Linux

Use the following flags to control how `cmake` builds the source:

    Debug Release RelWithDebInfo Profile

For instance, to profile using `gprof` build with

    cmake -DCMAKE_BUILD_TYPE=Profile .

### Install/Uninstall for expert users

The Dart CMake supports `sudo make install` and `sudo make uninstall` commands.

## Install GRIP
DART can be used on its own, but the easiest way to get started is by [installing GRIP](https://github.com/dartsim/grip/wiki/Linux-installation), a cross-platform user interface framework for developing applications that use DART.