### Supported Platforms

Dart has been tested to run with Lion 10.7 and Mountain Lion 10.8 with Clang and Xcode 4.5.X and 4.6.X headers/tools.

### Getting headers/developer tools

Mac OS does not ship with system headers and compiler tools by default; the easiest way to get it all is by installing Xcode through the app store.

Xcode is Apple's full-fledged development environment for Mac/iPhone/iPad apps, but can also be used for developing in a number of standard languages (C, C++, Ruby, web languages, etc.), so it's a great IDE to have installed anyway.

## Installation

### The *best* way (with Homebrew stable)

Install homebrew (http://mxcl.github.com/homebrew/). The install should look something like:

    ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)"

But go to the brew homepage for the latest method. http://mxcl.github.com/homebrew/

**If you installed from the prior golems/dartsim,** uninstall dartsim, grip, and the tap:

    brew uninstall grip
    brew uninstall dart
    brew untap golems/dart
    brew cleanup

Add the dartsim/homebrew-dart repo as a tap so the formulae will be found

    brew tap dartsim/dart

Also add homebrew's science tap for the FLANN formula

    brew tap homebrew/science

Now you can install dart!

    brew install dartsim

Or if you you want the latest from the master branch

    brew install --HEAD dartsim

### Manual installation with Homebrew

If you really want to, you can manually install dependencies. You really won't gain anything unless you need to use specific version of dependencies.

    brew install git
    brew install cmake
    brew install flann
    brew install boost
    brew install eigen

**NOTE:** Mac OS X ships with a default version of git in `/usr/bin`; unless you change your $PATH variable to load `/usr/local/bin` before `/usr/bin`, `which git` will continue to use the system version of git.

The rest of the dependencies can be installed with these scripts

    brew install https://raw.github.com/golems/homebrew-dart/master/tinyxml.rb
    brew install https://raw.github.com/golems/homebrew-dart/master/tinyxml2.rb
    brew install https://raw.github.com/golems/homebrew-dart/master/assimp3.rb
    brew install https://raw.github.com/golems/homebrew-dart/master/libccd.rb
    brew install https://raw.github.com/golems/homebrew-dart/master/fcl.rb
    brew install https://raw.github.com/golems/homebrew-dart/master/gtest.rb

After this you should be able to clone the DART repository and compile it. If you don't need to work on DART development, you can install the latest stable version of DART through brew as well (preferred):

    # Install latest stable
    brew install https://raw.github.com/golems/homebrew-dart/master/dartsim.rb
    # Install from HEAD (latest on github master branch)
    brew install --HEAD https://raw.github.com/golems/homebrew-dart/master/dartsim.rb