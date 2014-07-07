## Supported Platforms

We support Ubuntu 32 and 64 bit 12.04 (Precise), 13.10 (Saucy), and 14.04 (Trusty) systems. 12.10 (Quantal), 13.04 (Raring) finished [their lifetimes](https://wiki.ubuntu.com/Releases). At the same time we have a CI system that builds DART on a 32 bit machine regularly. It says currently DART is ![Build Status](https://api.travis-ci.org/golems/dart.png?branch=master) build status.

## Dependencies

DART requires the following dependencies:

* Mandatory
  * OpenGL libraries
  * libassimp3, libassimp-dev (>=3.0)
  * libeigen3-dev
  * libboost-all-dev (=1.46 if precise or =1.49 if quantal)
  * flann (>=1.8)
  * libccd (>=1.4) 
  * libfcl (>=0.2.7, compiled with boost 1.46 in precise and 1.49 in quantal) libraries
  * urdfdom_headers
  * urdfdom
  * console_bridge
* Optional
  * nlopt
  * ipopt
  * snopt

The installation procedure below will install all these dependencies. If you have any issues during installation refer the [[FAQ]] section.

## Install DART

#### Adding Personal Package Archives (PPA's) for DART and dependencies

```
sudo apt-add-repository ppa:libccd-debs
sudo apt-add-repository ppa:fcl-debs
sudo apt-add-repository ppa:dartsim
sudo apt-get update
```

Note that adding these PPA's may cause conflicts with ROS.

#### Install DART-Core

```
sudo apt-get install libdart-core4-dev
```

#### Install DART

```
sudo apt-get install libdart4-dev
```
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