## **[caution] This page is under development and is buggy**

### Supported Platforms

Dart has been tested to run with Lion 10.7 and Mountain Lion 10.8 with Clang and Xcode 4.5.X and 4.6.X headers/tools. For Mavericks users, please see instructions at the bottom of this page (Thanks to Andrew Silva, Ashu Gupta, and Mukul Sati for providing the step-by-step instructions).


### Getting headers/developer tools

Mac OS does not ship with system headers and compiler tools by default; the easiest way to get it all is by installing Xcode through the app store.

Xcode is Apple's full-fledged development environment for Mac/iPhone/iPad apps, but can also be used for developing in a number of standard languages (C, C++, Ruby, web languages, etc.), so it's a great IDE to have installed anyway.

## Installation

### The *best* way (with Homebrew stable)

Install [homebrew](http://brew.sh/). The install should look something like:

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

But go to the brew homepage for the latest method. https://github.com/Homebrew/homebrew

**If you installed from the prior golems/dartsim,** uninstall dartsim and the tap:

    brew uninstall dart
    brew untap golems/dart
    brew cleanup

Add the [dartsim/homebrew-dart repo](https://github.com/dartsim/homebrew-dart) as a tap so the formulae will be found

    brew tap dartsim/dart

Also add homebrew's science tap for the [FLANN formula](https://github.com/Homebrew/homebrew-science/blob/master/flann.rb)

    brew tap homebrew/science

Now you can install dart!

    brew install dartsim/dart/dartsim

Or if you you want the latest from the master branch

    brew install --HEAD dartsim

### Manual installation with Homebrew

If you are Mavericks users or you want to use specific version of dependencies, you can manually install dependencies.

#### Mandatory dependencies

    brew install git
    brew install cmake
    brew install eigen
    brew install assimp
    brew install boost
    brew install homebrew/science/libccd
    brew install dartsim/dart/fcl
    brew install homebrew/science/flann
    brew install tinyxml
    brew install tinyxml2
    brew install ros/deps/urdfdom

#### Optional dependencies

    brew install homebrew/science/nlopt

After this you should be able to clone the DART repository and compile it.
