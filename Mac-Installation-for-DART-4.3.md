# Build Environments

### Supported Platforms

DART has been tested to run on OS X Yosemite‎ (version 10.10) with [clang](http://clang.llvm.org/).

### Getting headers/developer tools

Mac OS does not ship with system headers and compiler tools by default; the easiest way to get it all is by installing Xcode through the app store.

Xcode is Apple's full-fledged development environment for Mac/iPhone/iPad apps, but can also be used for developing in a number of standard languages (C, C++, Ruby, web languages, etc.), so it's a great IDE to have installed anyway.



# Install DART using Homebrew

If you want to use dart as a dependent library for your development, then installing dart using [Homebrew](http://brew.sh/) is the most convenient way.

### Clean up

Note: If you're going to install Homebrew as a first time, then please skip this step.

1. If you installed dart from the prior golems/dartsim, uninstall dartsim and the tap:
  ```
  brew uninstall dart
  brew untap golems/dart
  ```

1. Make sure that Homebrew is healthy before you go to next steps with:
  ```
  brew update
  brew cleanup
  brew doctor
  ```

### Install Homebrew

You can find the install command in [Homebrew's website](http://brew.sh/). It should look something like:

```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### Tabbing Required Tabs

1. Add [dartsim/dart](https://github.com/dartsim/homebrew-dart) tap so formulae of dart and the dependencies will be found
  ```
  brew tap dartsim/dart
  ```

1. Also add [homebrew/science](https://github.com/Homebrew/homebrew-science) tap for [libccd formula](https://github.com/Homebrew/homebrew-science/blob/master/libccd.rb) and [flann formula](https://github.com/Homebrew/homebrew-science/blob/master/flann.rb)
  ```
  brew tap homebrew/science
  ```

### Install DART

Now you can install dart with the following command:
```
brew install dartsim
```

  * If you want the latest version from the master branch
  ```
  brew install dartsim --HEAD
  ```

  * If you want dart-core only
  ```
  brew install dartsim --core-only
  ```



# Install DART from source using Homebrew

### Install Required Dependencies

* dart-core
  ````
  brew install git
  brew install cmake
  brew install eigen
  brew install assimp
  brew install boost
  brew install homebrew/science/libccd
  brew install dartsim/dart/fcl
  ````

* dart
  ```
  brew install homebrew/science/flann
  brew install tinyxml
  brew install tinyxml2
  brew install ros/deps/urdfdom
  ```

### Optional Dependencies

* Bullet Collision Detector Support

  To use bullet's collision detection routine, bullet is needed.
  ```
  brew install bullet
  ```

* NLopt Optimization Support
  ```
  brew install homebrew/science/nlopt
  ```

* IPopt Optimization Support
  ```
  brew install homebrew/science/ipopt
  ```

### Build and Install DART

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