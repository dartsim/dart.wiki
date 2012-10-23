### Supported Platforms

1. Windows 7 32/64 bit (Visual Studio 10)

### Prerequisites 

DART requires OpenGL libraries, Boost and Flann libraries. It also requires other dependencies (tinyxml2, gtest,...), but they are compiled as a part of the make process.

We borrow the Boost and Flann binaries from the [PCL repositories]. Please install these two libraries. (http://www.pointclouds.org/downloads/windows.html).

For visualization you will need Glut. This does not come with windows. You can download and install these binaries: (http://mike.golems.org/WinGlut.msi)

##### Boost

http://boostpro.com/download/boost_1_51_setup.exe

##### Other Prerequisites

https://github.com/downloads/golems/dart/Golems.msi

##### CMake

You will also need CMake to create the build environment for your system. Download the latest binaries for CMake for your system here:

http://www.cmake.org/cmake/resources/software.html

### Pre-make configurations

After installing the dependencies

Run CMake (cmake-gui). Select the directory where you downloaded DART. Name a directory where you want Visual Studio or your preferred compiler to place the project files. You should probably place it under the DART directory, so something like ([path...]/dart/VS2010) when your DART download is in ([path...]/dart/).

Click "Configure" and choose your development environment (Visual Studio 10).

Click "Generate"

### Make and Install

The previous process should create a working environment. you can now go to the project directory, open the project or solution file and compile it. There are a number of sample applications that will help you get started using DART. 

You can also "make install." In Visual Studio this is implemented by building the "INSTALL" project in the dart.sln solution. This will place the DART libraries and includes under C:/Golems/lib and C:/Golems/include/dart. Now you can create DART project files anywhere by including these directories as additional library and include directories.