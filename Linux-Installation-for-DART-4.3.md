# Build Environments

#### Supported Platforms

We support Ubuntu 32 and 64 bit **14.04 LTS (trusty)** and **14.10 (utopic)** systems.



# Install DART using Ubuntu packages

If you want to use dart as a dependent library for your development, then installing dart using Ubuntu packages is the most convenient way. DART 4.3 debian packages are provided for 14.04 LTS (trusty) and 14.10 (utopic).

1. Adding Personal Package Archives (PPA's) for DART and dependencies

  * trusty
  ```
  sudo apt-add-repository ppa:libccd-debs
  sudo apt-add-repository ppa:fcl-debs
  sudo apt-add-repository ppa:dartsim
  sudo apt-get update
  ```

  * utopic
  ```
  sudo apt-add-repository ppa:dartsim
  sudo apt-get update
  ```

2. Install DART

  * dart-core only
  ```
  sudo apt-get install libdart-core4-dev
  ```

  * dart
  ```
  sudo apt-get install libdart4-dev
  ```



# Install DART from source

#### Install Required Dependencies

Make sure you have removed the DART packages:
  ```
  sudo apt-get remove libdart*
  ```

Install prerequisites. A clean Ubuntu system will need:

  * trusty

    * dart-core
    ```
    sudo apt-get install build-essential cmake pkg-config git
    sudo apt-get install libassimp-dev libccd-dev libfcl-dev
    sudo apt-get install libxi-dev libxmu-dev freeglut3-dev
    ```

    * dart
    ```
    sudo apt-get install libflann-dev libboost-all-dev 
    sudo apt-get install libtinyxml-dev libtinyxml2-dev
    sudo apt-get install liburdfdom-dev liburdfdom-headers-dev
    ```

  * utopic

    * dart-core
    ```
    sudo apt-get install build-essential cmake pkg-config git
    sudo apt-get install libassimp-dev libccd-dev libfcl-dev
    sudo apt-get install libxi-dev libxmu-dev freeglut3-dev
    ```

    * dart
    ```
    sudo apt-get install libflann-dev libboost-all-dev 
    sudo apt-get install libtinyxml-dev libtinyxml2-dev
    sudo apt-get install liburdfdom-dev liburdfdom-headers-dev
    ```

#### Install Optional Dependencies

* Bullet Collision Detector Support

  To use bullet's collision detection routine, bullet is needed.
  ```
  sudo apt-get install libbullet-dev
  ```

* NLopt Optimization Support
  ```
  sudo apt-get install libnlopt-dev
  ```

* IPopt Optimization Support
  ```
  sudo apt-get install coinor-libipopt-dev
  ```

#### Build and Install DART

1. Clone the repository into a directory in your home folder:
    ```
    git clone git://github.com/dartsim/dart.git
    ```

1. Change directory to the DART repository and change branch to `tags/v4.3.4:
    ```
    cd dart
    git checkout tags/v4.3.4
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
