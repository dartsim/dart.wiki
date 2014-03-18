### Head (Version 4.0)

1. Fixed self collision bug
  * [Issue #125](https://github.com/dartsim/dart/issues/125)
1. Improved collision handling using Featherstone algorithm
  * [Issue #85](https://github.com/dartsim/dart/issues/87)
1. Added implicit joint spring force and damping force
1. Added planar joint
1. Added initial implementation of soft body dynamics
1. Added useful kinematical properties pertain to COM of skeleton
1. Renewed optimizer interface and added nlopt solver
  * [Pull request #152](https://github.com/dartsim/dart/pull/152)
1. Added initial implementation of inverse kinematics functions
  * [Pull request #154](https://github.com/dartsim/dart/pull/154)
1. Added optional collision detector: BulletCollision.
  * [Pull request #156](https://github.com/dartsim/dart/pull/156)

### Version 3.0 (2013-11-04)

- Removed Transformation classes. Their functionality is now included in joint classes.
- Added Featherstone algorithm. Can currently only be used without collision handling. The old algortihm is still present and used for that case.
- Removed kinematics namespace. Functionality is moved to dynamics classes.
- Added dart root namespace
- A lot of function and variable renames
- Added constraint namespace
- Added "common" namespace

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