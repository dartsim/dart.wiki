### Head (Version 4.0)

- Fixed self collision bug
  - Resolves [Issue #125](https://github.com/dartsim/dart/issues/125)
- Implicit joint spring force and damping force
- Recursive calculation of dynamics terms of equation of motion such as mass matrix, inverse mass matrix
  - Resolves [Issue #87](https://github.com/dartsim/dart/issues/87)
- Added Bullet collision detector

### Version 3.0 (2013-11-04)

- Remove Transformation classes. Their functionality is now included in joint classes.
- Add Featherstone algorithm. Can currently only be used without collision handling. The old algortihm is still present and used for that case.
- Remove kinematics namespace. Functionality is moved to dynamics classes.
- Add dart root namespace
- A lot of function and variable renames
- Add constraint namespace
- Some parsers, unit tests and apps have not been adapted to the changes yet and are therefore currently excluded from building.
- Add "common" namespace


[...]

### Version 2.6 (2013-09-07)

- Clean-up of build system:
  - Renamed DART_INCLUDEDIR to the standard-compliant DART_INCLUDE_DIRS in CMake files. Users need to adapt their CMake files for this change.
  - Users no longer need to call find_package(DARTExt) in the CMake files. A call to find_package(DART) also finds its dependencies now.
  - Allow user to overwrite installation prefix
  - Add possibility to include DART header files as '#include \<dart/dynamics/Skeleton.h\>' in addition to '#include \<dynamics/Skeleton.h\>'
  - Allow out-of-source builds
- URDF loader:
  - Major clean-up
  - Consider mesh scaling factor

### Version 2.5 (2013-07-16)

- Replaced robotics::World with simulation::World
- Removed robotics::Robot
- Added simulation::SimWindow
- Some speed-up of Eigen calculations
- Added abstract trajectory interface
- ConstraintDynamics handles contact, joint limit and other constraint forces simultaneously
- Improved Lemke algorithm for solving LCP
- Renamed skeletonDynamics::getQDotVector() to getPoseVelocity()
- Added abstract CollisionDetector interface allowing for multiple different collision detector implementations.
- Created math namespace
- Added System class as base class to Skeleton and Joint
- URDF loader: Removed ability to load nonstandard URDF files with an object tag
- Added support for multiple shapes per BodyNode
- Made urdfdom a dependency instead of including it in the DART source
- Added function to CollisionDetector to let user check a specific pair of BodyNodes for collision

### Version 2.4 (2013-03-05)

- Mass and inertia are no longer stored in Shape but in BodyNode.
- Different shapes for collision and visualization (not just different meshes)
- Shapes are no longer centered at the COM but can be transformed independently relative to the link frame.
- Improved URDF support
  - Support for non-mesh shapes
  - Does not create dummy root nodes anymore
  - Support for continuous joints
  - Support for arbitrary joint axes for revolute joints (but not for prismatic joints) instead of only axis-aligned joint axes
  - Support for relative mesh paths even if the robot and world URDF files are in different directories
  - All supported joint types can be root joints
- Clean-up of the Robot class
- Removed Object class
- More robust build and installation process on Linux