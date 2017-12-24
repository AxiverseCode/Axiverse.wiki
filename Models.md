## Models
In memory, models contain geometry data, materials, rigging, animation, events, as well as other specialized objects such as particle system. In addition, there can be several different versions of the geometry data at different LODs. We can attach simplified mesh to be used for advanced collisions or attach different collision primitives to the rigging.
Different pieces of data in a mesh can be joined in one file or different ones. Often larger resources such as textures, sound effects, etc. are in separate files for easier modification as well as being able to be shared across multiple models.

## Generation
There are instances where you want to be able to either generate or manipulate meshes and models computationally. There are ways to interact with the models programmatically and have the changes be dynamically uploaded to the device before rendering.

- Billboards
- Particle Systems
- Ribbon Systems

# Prefabs
In addition to models, we allow prefabs, which contain one or more models as well as any number of attributes attached to it. This can be to modify textures or set different properties which can be used in-game. Prefabs are templates for entities and entities are most commonly created from the prefabs.
