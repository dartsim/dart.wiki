### Linux

1. I get Boost errors in FCL while compiling Dart.

This will happen in Linux if you are using a libfcl debian is compiled on a different system or architecture than the one you are trying to use it on. The libfcl debian we provide through our apt repo is compiled on Ubuntu 12.04 with Boost 1.49. To fix it download fcl from source and install it manually.

    git clone git@github.com:golems/fcl.git
    git checkout debian_gen
    cpack -G DEB
    sudo dpkg -i libfcl*.deb

### Mac

1. I get flann errors while compiling Dart.

You are mostly using an old version of flann that came with homebrew. Uninstall flann, update brew list and install flann again. Clear your brew cache before you install flann again. Make sure you install flann >= 1.8.

    brew uninstall flann
    brew update
    rm -rf brew --cache (this instruction will vary depending on your terminal)
    brew install flann