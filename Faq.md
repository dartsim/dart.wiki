## Frequently Asked Questions

1. I get Boost errors in FCL while compiling Dart.
  
This will happen in Linux if you are using a libfcl debian is compiled on a different system or architecture than the one you are trying to use it on. To fix it download fcl from source and install it manually.

    git clone git@github.com:golems/fcl.git
    git checkout debian_gen
    cpack -G DEB
    sudo dpkg -i libfcl*.deb

