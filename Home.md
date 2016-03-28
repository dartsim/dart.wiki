<a href="http://dartsim.github.io/"><img src="https://github.com/dartsim/dart/blob/master/doxygen/DART%20logo.png" align="middle" height="96"  ></a>  [![Build Status](https://travis-ci.org/dartsim/dart.png?branch=master)](https://travis-ci.org/dartsim/dart)
[![Build status](https://ci.appveyor.com/api/projects/status/6rta8olo95bpu84r/branch/master?svg=true)](https://ci.appveyor.com/project/jslee02/dart/branch/master)
[![Coverage Status](https://coveralls.io/repos/github/dartsim/dart/badge.svg?branch=master)](https://coveralls.io/github/dartsim/dart?branch=master)
[![Documentation Status](https://readthedocs.org/projects/dart/badge/?version=release-5.1)](http://dart.readthedocs.org/en/release-5.1/?badge=release-5.1)

=======

[DART](http://dartsim.github.io/) (Dynamic Animation and Robotics Toolkit) is a collaborative, cross-platform, open source library created by the [Georgia Tech](http://www.gatech.edu/) [Graphics Lab](http://www.cc.gatech.edu/~karenliu/Home.html) and [Humanoid Robotics Lab](http://www.golems.org/). The library provides data structures and algorithms for kinematic and dynamic applications in robotics and computer animation. DART is distinguished by its accuracy and stability due to its use of generalized coordinates to represent articulated rigid body systems and Featherstone's Articulated Body Algorithm to compute the dynamics of motion. For developers, in contrast to many popular physics engines which view the simulator as a black box, DART gives full access to internal kinematic and dynamic quantities, such as the mass matrix, Coriolis and centrifugal forces, transformation matrices and their derivatives. DART also provides efficient computation of Jacobian matrices for arbitrary body points and coordinate frames. The frame semantics of DART allows users to define arbitrary reference frames (both inertial and non-inertial) and use those frames to specify or request data. For air-tight code safety, forward kinematics and dynamics values are updated automatically through lazy evaluation, making DART suitable for real time controllers. Contacts and collisions are handled using an implicit time-stepping, velocity-based LCP (linear-complementarity problem) to guarantee non-penetration, directional friction, and approximated Coulomb friction cone conditions. DART has applications in robotics and computer animation because it features a multibody dynamic simulator and tools for control and motion planning. Multibody dynamic simulation in DART is an extension of [RTQL8](https://bitbucket.org/karenliu/rtql8), an open source software created by the Georgia Tech Graphics Lab.

DART is fully integrated with [Gazebo](http://gazebosim.org/), a multi-robot simulator for outdoor environments. DART supports most features provided in Gazebo, including the link structure, sensor simulation, and all the joint types. DART also supports models in [URDF](http://wiki.ros.org/urdf), [SDF](http://sdformat.org/), and VSK file formats.

#### Project Statistics

| Measurement            | v2.6 | v3.0 | v4.3 | v5.1 |
| ---------------------- | ---- | ---- | ---- | ---- |
| Lines of code          |  26k |  24k |  39k |  58k |
| Lines of comments      |  10k |  10k |  18k |  26k |
| Test function coverage |   -  |   -  |   -  |   -  |