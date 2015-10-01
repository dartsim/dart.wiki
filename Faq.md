NOTE: This page is outdated.

### Linux

#### I get Boost errors in FCL while compiling Dart.

This will happen in Linux if you are using a libfcl debian is compiled on a different system or architecture than the one you are trying to use it on. The libfcl debian we provide through our apt repo is compiled on Ubuntu 12.04 with Boost 1.49. To fix it download fcl from source and install it manually.

    git clone git@github.com:golems/fcl.git
    git checkout debian_gen
    cpack -G DEB
    sudo dpkg -i libfcl*.deb

***

####  I have ROS (Robot Operating System) installed and I get CMake or Installation errors.

These errors are caused because ROS uses an older flann version (1.7), while we use the latest version (1.8). Sometimes even the assimp version is older and it depends on how you have configured your ROS system.

One solution is to forcefully uninstall the current flann version that ROS provides and then install ours. To uninstall the current flann or assimp version, without removing its dependencies, use

      sudo dpkg -r --force-depends "package"

The other solution is to install flann or assimp from source ([Refer](https://github.com/golems/dart/wiki/Linux-installation)). Then run `ccmake .` and show cmake the location where assimp and flann is installed. Change `FLANN_INCLUDEDIR` and/or  `ASSIMP_INCLUDEDIR`.

***
### Mac

#### I get flann errors while compiling Dart.

You are mostly using an old version of flann that came with homebrew. Uninstall flann, update brew list and install flann again. Clear your brew cache before you install flann again. Make sure you install flann >= 1.8.

    brew uninstall flann
    brew update
    rm -rf brew --cache (this instruction will vary depending on your terminal)
    brew install flann