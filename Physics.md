A simple physics system allows us to simulate rigid body dynamics.

## Spatial Index
In order to perform fast collision detection, we use a spatial index to keep track of the objects in space. This is some kind of spatial partition data structure such as a binary tree or oct-tree.

## Collision Detection
Using the standard two pass broad-phase/narrow-phase collision detection, we first do an approximate calculation to eliminate as many pairs which we know cannot collide and then perform more precise collision detection in the narrow-phase pass on all remaining pairs.

## Constraint Solvers
After collisions have been detected, we apply solvers to them to enforce the laws of physics we are trying to simulate. In addition to handling collisions, these constraint solvers also enforce joints and other constraints.