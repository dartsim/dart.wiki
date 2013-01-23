### Supported Platforms

1. Debian Ubuntu 12.04 LTS 64 bit

### Introduction 

DART requires OpenGL libraries, assimp, Eigen3, Boost, Flann, ccd and FCL libraries. Debian installers for these can be accessed through our apt-repo or [download](http://dart.golems.org/) page. A sample repository contains example programs for using this simulator.

### Install from apt repo

We have an apt repo which can provide debian binaries for the amd64 architecture. Add the following repo to your apt source

    deb http://dart.golems.org/apt golems-sim main

Then you can update apt-get and install 
    
    sudo apt-get update
    sudo apt-get install grip

### Install from source

Install all the pre-requisites using

    sudo apt-get install freeglut3 freeglut3-dev libglu1-mesa-dev libboost-all-dev cmake cmake-curses-gui libeigen3-dev libassimp3 libassimp-dev libxmu-dev libxi-dev libwxgtk2.8-dev libgtest-dev

Install flann, libccd and libfcl from debian binaries on the [download](http://dart.golems.org/) page. For debian users you must compile the [debian branch of fcl](https://github.com/golems/fcl/tree/debian_gen) from source.

    wget http://dart.golems.org/downloads/libccd-<version,arch>.deb
    wget http://dart.golems.org/downloads/libfcl-<version,arch>.deb
    wget http://dart.golems.org/downloads/flann-<version,arch>.deb
    wget http://dart.golems.org/downloads/dart-<version,arch>.deb
    wget http://dart.golems.org/downloads/grip-<version,arch>.deb

Use the file with the latest version and correct architecture for your system. To install this file use

    sudo dpkg -i <filename>.deb

### Download samples code

The GRIP sample code is in a git repository. You can clone the repository using

    git clone git://github.com/golems/grip-samples.git

For trying the cubes examples,

    cd grip-samples/cubesTab
    cmake .
    make
    ./cubesTab

GRIP should work now. You can load the cubes scene by using File > Load. Use scenes/cubesWorld.urdf. Three cubes should show in the world. Go in the CubesTab Tab and "Add floor". Play the Play button.

### Profiling code on Linux

To profile using `gprof` build with

    cmake -DCMAKE_BUILD_TYPE=Profile .

on `dart`, `grip` and the samples. On termination, the program will automatically generate a `gmon.out` file.