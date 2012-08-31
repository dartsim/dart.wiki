### Supported Platforms

1. Debian Ubuntu 12.04 LTS 64 bit

### Pre-requisites 

DART requires OpenGL libraries, Boost and Flann libraries. It also requires other dependencies (tinyxml2, gflags, glogs, assimp), but they are compiled as a part of the make process.

We borrow the Flann binary from the [PCL repositories](http://www.pointclouds.org/downloads/linux.html).  

    sudo apt-get install freeglut3 freeglut3-dev libglu1-mesa-dev libboost-all-dev cmake cmake-curses-gui
    sudo add-apt-repository ppa:v-launchpad-jochen-sprickerhof-de/pcl
    sudo apt-get install libflann-dev

### Pre-make configurations

We use the [GRIP](https://github.com/golems/grip/wiki) frontend. So, we switch off old DART UI related code.

    cd dart 
    cmake .
    ccmake .

Set <code>DART_UI=OFF</code>. Press 'c' and 'g' to configure and generate the new Makefile.

### Make and Install

Make should compile all the required dependencies, the main source code and unit-tests. To use DART with other libraries, you have to install it in your system. 

    make
    sudo make install 

Optionally, to get a more cleaner install do a checkinstall

    sudo checkinstall

Now you should be done with DART. Go over to [GRIP](https://github.com/golems/grip/wiki) installation.