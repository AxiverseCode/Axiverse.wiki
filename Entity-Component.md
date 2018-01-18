The core data representation of the scene is held in an entity component model. Entities represent a conceptual model and has various components which represent different attributes and properties of the model.
Components

## Entities
Entities are conceptual placeholders containing a number of components. They represent a grouping of properties.

## Components
Components represent a number of related properties on an entity.

## Indexes
In addition to the entity tree, we hold different indexes to speed up lookup of entities. Some of the most important indexes act on spatial data, easily culling entities which are not in the frustum or performs other spatial functions for systems such as physics. These systems can listen to notifications from changes to the entities or components or they can update manually per frame. This is up to the index itself.
Systems

In ECS, the components do not perform significant functions themselves. Instead, we have systems which traverse the entity tree looking for entities which it affects.
- Physics Engine
- Predictive Modeling & Resolution
- Network Synchronization
- Path Planning

In order to simulate, we do a map reduce, working from large scale tasks to small scale tasks. Then we fold up and perform any conflict resolution if there are states which are incompatible. We allow a margin of error either by computation time or accuracy as needed by the simulation.