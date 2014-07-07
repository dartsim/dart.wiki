### Supported Platforms

1. Windows 7 32/64 bit, Visual Studio 2010/2012/2013 32 bit

### Prerequisites 

##### Boost

Download Boost 1.55 headers and binaries from http://sourceforge.net/projects/boost/files/boost-binaries/1.55.0-build2/. (BoostPro is no longer offering boost binary packages) Select proper files for your Visual Studio version.

* Note: If CMake can not find boost properly, then set Boost_INCLUDE_DIR, Boost_SYSTEM_LIBRARY_DEBUG, and Boost_SYSTEM_LIBRARY_RELEASE manually.

##### Other Prerequisites


The installer provided below installs prerequisites for DART and sets the PATH environment variable for boost.

* [DART prerequisites for Visual Studio 2010 (VS10) - Multi-threaded DLL](http://www.prism.gatech.edu/~jlee3043/dart/DART%204.0.0-Prerequisites-VS10-x86.msi)
* [DART prerequisites for Visual Studio 2012 (VS11) - Multi-threaded DLL](http://www.prism.gatech.edu/~jlee3043/dart/DART%204.0.0-Prerequisites-VS11-x86.msi)
* [DART prerequisites for Visual Studio 2012 (VS11) - Multi-threaded](http://www.prism.gatech.edu/~jlee3043/dart/DART%204.0.0-Prerequisites-VS11-x86-mt.msi)
* [DART prerequisites for Visual Studio 2013 (VS12) - Multi-threaded DLL](http://www.prism.gatech.edu/~jlee3043/dart/DART%204.0.0-Prerequisites-VS12-x86.msi)

Reboot is required to finish installing `DART prerequisites` for updating environment variables for boost.

The prerequisites installed by this installer are:
- Assimp
- libccd
- Eigen
- FCL
- FLANN
- GLUT
- googletest
- tinyxml
- tinyxml2
- urdfdom
- urdfdom_headers
- console_bridge

We recommend not changing the default install location.

##### CMake

You will also need CMake to create the build environment for your system. Download the latest binaries for CMake for your system here:

http://www.cmake.org/cmake/resources/software.html

##### nlopt (optional)

Download precompiled 32-bit or 64-bit Windows DLL files from http://ab-initio.mit.edu/wiki/index.php/NLopt_on_Windows and extract the zip file to certain directory e.g., C:/dart-prerequisites/. When you configure cmake, set NLOPT_INCLUDE_DIRS and NLOPT_LIBRARY_DIRS to the directory.

##### TortoiseGit (optional)

To download the source code using GIT we recommend using TortoiseGit.

http://code.google.com/p/tortoisegit/wiki/Download

### DART Source

##### Using GIT

If you have a GIT client installed, clone the DART repository from https://github.com/dartsim/dart.git. Checkout the tagged version with the highest version number. To do that, choose "Switch/Checkout..." from the TortoiseGit context menu. In the window that appears select the "Tags" option and choose the highest version number from the drop-down menu.

If you are developing DART or want to stay up-to-date with the most recent development (at the expense of using an untested version), just stay on the master branch instead of checking out a tagged version.

##### Download as zip file

Go to https://github.com/dartsim/dart/tags and download the source code for the highest version number. Unpack it.

### Generate Project Files

Run CMake (cmake-gui). Select the directory where you downloaded DART. Name a directory where you want the Visual Studio project files to be placed. You should probably place it under the DART directory, e. g. "[DART directory]\build"

Click "Configure" and choose your development environment (Visual Studio 10).

If you did not install the DART prerequisites in the default install location, you need to change CMAKE_INSTALL_PREFIX to your install location, and click "Configure" again.

Click "Generate"

### Build and Install

The previous process should create Visual Studio project files. Open "[DART directory]\build\dart.sln". Choose the "Release" configuration. Right click on the "INSTALL" project and choose "Build". This will build and install DART in C:\Golems or the install location you chose. Do the same for the "Debug" configuration.