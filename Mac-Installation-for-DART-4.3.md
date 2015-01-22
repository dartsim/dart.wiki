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

    brew install dartsim

Or if you you want the latest from the master branch

    brew install --HEAD dartsim

### Manual installation with Homebrew

If you are Mavericks users or you want to use specific version of dependencies, you can manually install dependencies.

#### Mandatory dependencies

    brew install git
    brew install cmake
    brew install flann
    brew install boost
    brew install eigen
    brew install tinyxml
    brew install tinyxml2
    brew install homebrew/science/libccd
    brew install ros/deps/urdfdom
    brew install ros/deps/urdfdom_headers
    brew install ros/deps/console_bridge
    brew install ros/deps/gtest

#### Optional dependencies

    brew install nlopt

**NOTE:** Mac OS X ships with a default version of git in `/usr/bin`; unless you change your $PATH variable to load `/usr/local/bin` before `/usr/bin`, `which git` will continue to use the system version of git.

The rest of the dependencies can be installed with these scripts

    brew install https://raw.github.com/dartsim/homebrew-dart/master/fcl.rb

After this you should be able to clone the DART repository and compile it. If you don't need to work on DART development, you can install the latest stable version of DART through brew as well (preferred):

    # Install latest stable
    brew install https://raw.github.com/dartsim/homebrew-dart/master/dartsim.rb
    # Install from HEAD (latest on github master branch)
    brew install --HEAD https://raw.github.com/dartsim/homebrew-dart/master/dartsim.rb

### Installing DART on Mavericks
Run everything as described above up until the install of FCL
then:
Open Finder, and find the “Go” menu at the top. Select “Go To Folder” and go to folder /usr/local
From there, navigate to Cellar, and you’ll see a list of all directories installed by home-brew.
Go online to https://github.com/dartsim , and scroll down to the FCL library. Download it as a zip and drag it into the list of directories that home-brew has installed.
Navigate to the CMakeLists.txt file within fcl (full director should be /usr/local/Cellar/fcl/CMakeLists.txt
Go to line 115, and delete the fatal error message, replacing it with:  
```   	 
set(CCD_LIBRARIES "ccd")
set(CCD_INCLUDE_DIRS "/usr/local/include/ccd")
set(CCD_LIBRARY_DIRS "/usr/local/lib")
```
create a folder within FCL called build
inside Terminal, navigate to that folder (cd /usr/local/Cellar/fcl/build ) and enter the command: (including the dots)
```
cmake ..
```
once that finishes, enter the command: 
```
make
```
and once that finishes, enter the command: 
```
make install
```
After that, the process needs to be repeated (without the CMakeFile.txt edit) for a few more libraries.
Return to https://github.com/dartsim , and download assimp, tinyxml, urdfdom_headers, console_bridge, and urdfdom.
Drag them all into the /usr/local/Cellar folder, with all of your other libraries
Add a “build” folder to each of them.

For each (preserving the order above), navigate to the build folder (using the cd command in Terminal) and enter the commands “cmake ..” “make” and “make install”. The order of makes has to be maintained to ensure dependencies are correctly found out during the installation.

Finally, use the cd command to navigate to the folder where you want to store DART, and  enter the command:
```
 git clone -b CS4496 https://github.com/dartsim/dart.git 
```
Create a build folder within your new download of DART, navigate to that folder within terminal, and enter the commands: ‘cmake ..’ and ‘make’. Don’t do make install.
Everything should now be in place. Within your build (build/bin) folder there will be the executables for apps, and after editing them just remake the ‘apps’ folder of your build to test out changes. (cd ~/dart/build/apps and make)