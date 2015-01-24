# Build Environments

#### Supported Platforms

DART has been tested to run on OS X Yosemite‎ (version 10.10) with [clang](http://clang.llvm.org/).

#### Getting headers/developer tools

Mac OS does not ship with system headers and compiler tools by default; the easiest way to get it all is by installing Xcode through the app store.

Xcode is Apple's full-fledged development environment for Mac/iPhone/iPad apps, but can also be used for developing in a number of standard languages (C, C++, Ruby, web languages, etc.), so it's a great IDE to have installed anyway.

# Install DART using Homebrew

#### Installing [Homebrew](http://brew.sh/)

The install should look something like:

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

Note: **If you installed from the prior golems/dartsim,** uninstall dartsim and the tap:

    brew uninstall dart
    brew untap golems/dart
    brew cleanup

Add the [dartsim/homebrew-dart repo](https://github.com/dartsim/homebrew-dart) as a tap so the formulae will be found

    brew tap dartsim/dart

Also add homebrew's science tap for the [FLANN formula](https://github.com/Homebrew/homebrew-science/blob/master/flann.rb)

    brew tap homebrew/science

Now you can install dart!

    brew install dartsim

Or if you you want the latest from the master branch

    brew install --HEAD dartsim



# Install DART from source using Homebrew

#### Install Required Dependencies

If you are Mavericks users or you want to use specific version of dependencies, you can manually install dependencies.

***dart-core***:

    brew install git
    brew install cmake
    brew install eigen
    brew install assimp
    brew install boost
    brew install homebrew/science/libccd
    brew install dartsim/dart/fcl

***dart***:

    brew install homebrew/science/flann
    brew install tinyxml
    brew install tinyxml2
    brew install ros/deps/urdfdom

#### Optional Dependencies

###### Bullet Collision Detector Support

To use bullet's collision detection routine, bullet is needed.

    brew install bullet

###### NLopt Optimization Support

    brew install homebrew/science/nlopt

###### IPopt Optimization Support

    brew install homebrew/science/ipopt


#### Build and Install DART

After this you should be able to clone the DART repository and compile it.

1. Clone the repository into a directory in your home folder:
    ```
    git clone git://github.com/dartsim/dart.git -b tags/v4.3.3
    ```

2. Change directory to the DART repository and create a build directory:
    ```
    cd dart
    mkdir build
    cd build
    ```

3. Configure and build dart:
    ```
    cmake ..
    make -j4
    ```
    Note: If you want build dart-core only, then:
    ```
    cmake .. -DBUILD_CORE_ONLY=On
    make -j4
    ```

4. Install DART:
    ````
    sudo make install
    ```
    Note: If you want to uninstall DART, then:
    ```
    sudo make uninstall
    ```