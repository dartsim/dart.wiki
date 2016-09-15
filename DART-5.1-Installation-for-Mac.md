# Build Environments

### Supported Platforms

DART 5.1 has been tested to run on OS X Mavericks (10.9), Yosemite‎ (10.10), and El Capitan (10.11) with [clang](http://clang.llvm.org/).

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

### Install DART 5

Now you can install dart with the following command:
```
brew install dartsim5
```

  * If you want the latest version from the master branch
  ```
  brew install dartsim5 --HEAD
  ```

  * If you want dart-core only
  ```
  brew install dartsim5 --core-only
  ```



# Install DART from source using Homebrew

First, install Homebrew by following [the previous instruction](https://github.com/dartsim/dart/wiki/Mac%20Installation%20for%20DART%205#install-homebrew).
### Install Required Dependencies

* dart-core
  ````
  brew install eigen
  brew install assimp
  brew install homebrew/science/libccd
  brew install dartsim/dart/fcl
  ````

* dart
  ```
  brew install boost
  brew install homebrew/science/flann
  brew install tinyxml
  brew install tinyxml2
  brew install ros/deps/urdfdom
  ```

### Install Optional Dependencies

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
    git clone git://github.com/dartsim/dart.git
    ```

1. Change directory to the DART repository and checkout the latest tag of DART 5, `v5.1.2`:

    ```
    cd dart
    git checkout tags/v5.1.2
    ```

1. Create a build directory:

    ```
    mkdir build
    cd build
    ```

1. Configure and build dart:

    ```
    cmake ..
    make -j4
    ```

    * Build Options

      * Build system 

        If you want to use Xcode to build DART, use cmake's generator option:
        ```
        cmake .. -G Xcode
        ```  
        You can find the list of generators you can use with `cmake --help`.

      * DART core

        If you want to build `dart-core` only then use the following flags:
        ```
        cmake .. -DBUILD_CORE_ONLY=ON
        ```

      * Build Type

        You can specify the build type [ Debug | Release | RelWithDebInfo | Profile ] as:
        ```
        cmake .. -DCMAKE_BUILD_TYPE=Debug
        ```
        The default build type is `Release`.

1. Install DART:

    ````
    sudo make install
    ```
    
    If you want to uninstall DART, then:
    ```
    sudo make uninstall
    ```