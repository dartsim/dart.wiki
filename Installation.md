
Setting up DART in Linux
=========================

1. Grab the latest Dart release from `github <https://github.com/golems/dart>`_

        git clone git@github.com:golems/dart.git

2. Call CMake

        cd dart
        cd bin
        cmake ..

3. Now proceed to execute the makefile generated. Since DART depends on a number of third-party libraries, the make process will give you errors, i.e.:

        make

![Dart Install Make screen](http://www.prism.gatech.edu/~ahuaman3/docs/GripDocs/_images/Dart_Install_Linux_make.png)


4. Do not worry, from the messages we can see that we are missing to install some stuff, i.e. *glog*. All the third-party libraries come with Dart. You probably have some installed on your machine, some other will need to be installed from the Dart folder. Here what worked for me:

      .. DANGER::
        
         In the following steps we will be generating third-party libraries. Dart will look for them in the folder **thirdparty/lib**. Hence, you have to **copy** the libraries generated in each folder (.a, .so) and put them in **thirdparty/lib** respectively. It is preferable if you change the prefix in configure so you don't install the libraries in /usr/local, unless you want to do so.

         I will avoid mentioning the "remember copying the library in thirdparty/lib", so be sure to do it. Check the output of make to check what libraries you have to install. PS.- The hell with headers, it looks like Dart read them from the src of the thirdparty folders, so only be sure to relocate the libraries.   
 

    + **Go to the third-party folder (we were in bin)**

           cd ..
           cd thirdparty

         + **Install glog**:
      
            .. code-block:: bash

               cd glog-0.3.1
               ./configure --prefix="/home/ana/Research/Grip/dart/thirdparty/BUILD"
               make
               make install

         + **Install gflags**:
           For some reason, the usual *configure, make and make install* did not work for me, I got an error of "no target configure.ac to makefile.in" or something. My workaround was just download a fresh version of gflags (as today the newest is 1.6.0) and replace the old one. Then the usual steps


            .. code-block:: bash

               cd gflags-1.6
               ./configure --prefix="/home/ana/Research/Grip/dart/thirdparty/BUILD"
               make
               make install

           **Note:** For some crazy reason you have to keep as the name of the folder *gflags-1.5*, so if you have made this step, be sure to put back the old name (gflags-1.5 instead of gflags-1.6), probably something must be changed in the CMakeLists.txt file but I am not in charge of that :). By now, do this dirty trick           
          
         + **Install ticpp**:
           For this guy we have to use premake. An executable of premake came shipped with Dart so don't worry.        

            .. code-block:: bash

               cd libticpp
               premake4 gmake 
               make config=debug
               make config=release

           Yes, build both build and release. And yes, do NOT write config=Release (As specified in the build_instructions.txt) but **config=release**, otherwise it will not generate the release version.

         + **Install gtest**:

            .. code-block:: bash

               cd gtest-1.6.0
               mkdir MyBuild
               cd MyBuild
               cmake .
               make 

         + **Install snopt**:
	   They are a bunch of fortran files, but do not be afraid, we will use gfortran. You can make your own Makefile (generating a library libsnopt.a)

            .. code-block:: make

               cd snopt
               make

            

   #. We are done. Now if you execute make in dart/bin you should get no errors

       