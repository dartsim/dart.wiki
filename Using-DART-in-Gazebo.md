In order to use DART, a full compilation of [Gazebo](http://www.gazebosim.org/) from source is needed. The install instruction can be found in [Gazebo website](http://gazebosim.org/tutorials?tut=install#CompilingFromSource(Ubuntu)). Once gazebo is built from source and installed, we can run Gazebo with DART engine in two ways:
* Specifying physics engine as DART in the Terminal:
```
gazebo -e dart
```
* Load world ([SDFormat](http://sdformat.org/)) file:
```xml
[dart_example.world]
<?xml version="1.0"?>
<sdf version="1.5">
  <world name="fluid_world">
    <physics type="dart">
      ...
    </physics>
```
```
gazebo worlds/dart_example.world
```