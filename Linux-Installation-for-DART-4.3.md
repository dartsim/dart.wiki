## Supported Platforms

We support Ubuntu 32 and 64 bit **14.04 LTS (trusty)** and **14.10 (utopic)** systems.

At the same time we have a CI system that builds DART on a 32 bit 12.04 LTS (with manually installed gcc 4.8 and boost 1.55) machine regularly. It says currently DART is ![Build Status](https://api.travis-ci.org/golems/dart.png?branch=master) build status.

## Install DART using Ubuntu packages

#### Adding Personal Package Archives (PPA's) for DART and dependencies

DART debian packages are provided for 14.04 LTS (trusty) and 14.10 (utopic)

***trusty***
```
sudo apt-add-repository ppa:libccd-debs
sudo apt-add-repository ppa:fcl-debs
sudo apt-add-repository ppa:dartsim
sudo apt-get update
```
***utopic***
```
sudo apt-add-repository ppa:dartsim
sudo apt-get update
```

#### Install DART

***dart-core*** only
```
sudo apt-get install libdart-core4-dev
```

***dart*** (dart-core included)
```
sudo apt-get install libdart4-dev
```

## Install DART from source

#### Prerequisites

Make sure you have removed the DART packages before installing from source:
```
sudo apt-get remove libdart*
```

#### Install Required Dependencies

Install prerequisites. A clean Ubuntu system will need:
***trusty***
```
# dart-core
sudo apt-get install build-essential cmake pkg-config git libassimp-dev libccd-dev libfcl-dev libxi-dev libxmu-dev freeglut3-dev
# dart
sudo apt-get install libflann-dev libboost-all-dev libtinyxml-dev libtinyxml2-dev liburdfdom-dev liburdfdom-headers-dev libgtest-dev
```
***utopic***
```
# dart-core
sudo apt-get install build-essential cmake pkg-config git libassimp-dev libccd-dev libfcl-dev libxi-dev libxmu-dev freeglut3-dev
# dart
sudo apt-get install libflann-dev libboost-all-dev libtinyxml-dev libtinyxml2-dev liburdfdom-dev liburdfdom-headers-dev libgtest-dev
```

Then download the most recent DART source code

    git clone git://github.com/dartsim/dart.git

You can leave this alone to get a clean and up-to-date version of dart, or you can make any changes you find necessary. To compile dart

    cd dart
    mkdir build
    cd build
    cmake ..
    make

This will safely replace the package that you previously installed using apt-get. It will include any changes you made to DART. To uninstall, run

    sudo apt-get remove dart

## Extras

#### Build flags on Linux

Use the following flags to control how `cmake` builds the source:

    Debug Release RelWithDebInfo Profile

For instance, to profile using `gprof` build with

    cmake -DCMAKE_BUILD_TYPE=Profile .

#### Install/Uninstall for expert users

The DART CMake supports `sudo make install` and `sudo make uninstall` commands.
