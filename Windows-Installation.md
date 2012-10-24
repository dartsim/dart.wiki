### Supported Platforms

1. Windows 7 32/64 bit (Visual Studio 10)

### Prerequisites 

##### Boost

Install Boost 1.51 using the installer provided by boostpro linked below. The installer lets you choose which variants to install. Select at least "Visual C++ 10.0", "Multithreaded debug DLL" and Multithreaded DLL". Do not change the install location.

You can also install a different boost version, but then the PATH environment variable does not get set correctly by the Golems installer below.

http://boostpro.com/download/boost_1_51_setup.exe

##### Other Prerequisites

The installer provided below installs GLUT and assimp and sets the PATH environment variable for boost.

https://github.com/downloads/golems/dart/Golems.msi

##### CMake

You will also need CMake to create the build environment for your system. Download the latest binaries for CMake for your system here:

http://www.cmake.org/cmake/resources/software.html

### DART Source

https://github.com/golems/dart/zipball/robotics

### Pre-make configurations

After installing the dependencies

Run CMake (cmake-gui). Select the directory where you downloaded DART. Name a directory where you want Visual Studio or your preferred compiler to place the project files. You should probably place it under the DART directory, e. g. "[DART directory]\build"

Click "Configure" and choose your development environment (Visual Studio 10).

Click "Generate"

### Make and Install

The previous process should create Visual Studio project files. Open "[DART directory]\build\dart.sln". Right click on the "INSTALL" project and choose "Build". Do this for the "Debug" and "Release" configurations. This will build and install DART in C:\Golems.