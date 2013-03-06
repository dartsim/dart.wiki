### Version 2.4 (2013-03-05)

- Mass and inertia are no longer stored in Shape but in BodyNode.
- Different shapes for collision and visualization (not just different meshes)
- Shapes are no longer centered at the COM but can be transformed independently relative to the link frame.
- Improved URDF support
  - Support for non-mesh shapes
  - Does not create dummy root nodes anymore
  - Supports more joint types
- Clean-up of the Robot class
- More robust build and installation process on Linux