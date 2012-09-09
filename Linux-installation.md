### Supported Platforms

1. Debian Ubuntu 12.04 LTS 64 bit

### Pre-requisites 

DART requires OpenGL libraries, Boost and Flann libraries. It also requires other dependencies (tinyxml2, gflags, glogs, assimp), but they are compiled as a part of the make process.

We borrow the Flann binary from the [PCL repositories](http://www.pointclouds.org/downloads/linux.html).  

    sudo apt-get install freeglut3 freeglut3-dev libglu1-mesa-dev libboost-all-dev cmake cmake-curses-gui
    sudo add-apt-repository ppa:v-launchpad-jochen-sprickerhof-de/pcl
    sudo apt-get install libflann-dev

### CMake configurations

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