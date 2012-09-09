### Supported Platforms

As of 9/9/2012 Dart has been tested on a (rather old) Macbook Core Duo running Snow Leopard.  

### Pre-requisites 

DART requires OpenGL libraries, Boost and Flann libraries. It also requires other dependencies (tinyxml2, gflags, glogs, assimp), but they are compiled as a part of the make process.

We borrow the Flann binary from the [PCL repositories](http://www.pointclouds.org/downloads/linux.html).  

A DMG with the Flann installer for mac can be obtained here: http://www.pointclouds.org/assets/files/dependencies/flann-1.7.1.dmg

A DMG with the Boost installer for mac can be obtained here: http://www.pointclouds.org/assets/files/dependencies/boost-1.47.0-2.dmg

### CMake build

    cd dart/bin
    cmake ..
    make .

####
On my macbook this is all that was needed in order to build, but if other packages are required, please document them here

--
Jon Scholz
9/9/2012